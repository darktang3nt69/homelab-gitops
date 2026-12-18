# Vault Setup Guide — Manual Post-Install Steps

Vault cannot be fully automated on first install. These steps must be run
ONCE after ArgoCD deploys the Vault Helm chart.

---

## Prerequisites

2026-12-18: no AWS prerequisite anymore. Auto-unseal is Shamir +
the vault-unsealer sidecar in vault-app.yaml, which reads 3 key shares
from the vault-unseal-keys SealedSecret (infrastructure/vault/sealed-secret.yaml).
That secret is created by Step 2 below, not before ArgoCD syncs.

(Previously required creating a vault-kms-credentials secret with AWS
KMS creds before first sync. Dropped after the AWS account became
unreachable and the KMS key died -- see git log for
argocd/apps/vault-app.yaml around 2026-12-18.)

---

## Step 1 — Verify Vault Pod is Running

```bash
kubectl get pods -n security
# vault-0   0/1   Running   0   2m
# Status 0/1 is normal — Vault starts sealed, not ready until initialized
```

---

## Step 2 — Initialize Vault

```bash
# exec into vault pod
kubectl exec -it vault-0 -n security -- vault operator init \
  -key-shares=5 \
  -key-threshold=3 \
  -format=json > vault-init.json

# CRITICAL: Save vault-init.json somewhere safe (password manager, printed)
# This file contains:
#   - 5 unseal keys (3-of-5 threshold)
#   - root token (initial admin access)
# NEVER commit this file to Git
cat vault-init.json
```

Unseal manually this one time (3 of the 5 keys):

```bash
kubectl exec -it vault-0 -n security -- vault operator unseal <key1>
kubectl exec -it vault-0 -n security -- vault operator unseal <key2>
kubectl exec -it vault-0 -n security -- vault operator unseal <key3>
```

Then create the vault-unseal-keys SealedSecret so every future pod
restart auto-unseals without manual steps (see sample at
infrastructure/vault/sealed-secret.yaml -- reseal with kubeseal using
3 of your own 5 keys as key1/key2/key3, same way the existing one was made):

```bash
kubectl exec -it vault-0 -n security -- vault status
# Initialized: true
# Sealed:      false   ← unsealed by the vault-unsealer sidecar ✅
```

---

## Step 3 — Login with Root Token

```bash
# get root token from init output
ROOT_TOKEN=$(cat vault-init.json | jq -r '.root_token')

# login
kubectl exec -it vault-0 -n security -- \
  vault login $ROOT_TOKEN
```

---

## Step 4 — Enable Audit Logging

```bash
kubectl exec -it vault-0 -n security -- \
  vault audit enable file file_path=/vault/audit/vault-audit.log

# verify
kubectl exec -it vault-0 -n security -- vault audit list
```

Audit logs ship to Loki via Promtail (configured when monitoring is deployed).

---

## Step 5 — Enable KV v2 Secret Engine

```bash
kubectl exec -it vault-0 -n security -- \
  vault secrets enable -path=secret kv-v2

# verify
kubectl exec -it vault-0 -n security -- vault secrets list
```

---

## Step 6 — Enable Kubernetes Auth Method

```bash
kubectl exec -it vault-0 -n security -- \
  vault auth enable kubernetes

# configure k8s auth
kubectl exec -it vault-0 -n security -- \
  vault write auth/kubernetes/config \
    kubernetes_host="https://kubernetes.default.svc:443"

# verify
kubectl exec -it vault-0 -n security -- vault auth list
```

---

## Step 7 — Create Namespaced Policies

```bash
# cert-manager policy — read Cloudflare token only
kubectl exec -it vault-0 -n security -- vault policy write cert-manager - <<EOF
path "secret/data/cloudflare/*" {
  capabilities = ["read"]
}
EOF

# Create k8s auth role for cert-manager
kubectl exec -it vault-0 -n security -- \
  vault write auth/kubernetes/role/cert-manager \
    bound_service_account_names=cert-manager \
    bound_service_account_namespaces=cert-manager \
    policies=cert-manager \
    ttl=1h
```

---

## Step 8 — Store Initial Secrets in Vault

```bash
# Cloudflare API token (used by cert-manager for DNS-01)
kubectl exec -it vault-0 -n security -- \
  vault kv put secret/cloudflare/api-token \
    api-token=<YOUR_CLOUDFLARE_TOKEN>

# verify
kubectl exec -it vault-0 -n security -- \
  vault kv get secret/cloudflare/api-token
```

---

## Step 9 — Revoke Root Token

After setup is complete, revoke the root token for security.
Generate a new one only when needed via unseal keys.

```bash
kubectl exec -it vault-0 -n security -- \
  vault token revoke $ROOT_TOKEN
```

---

## Verification

```bash
# Vault status
kubectl exec -it vault-0 -n security -- vault status

# List secret engines
kubectl exec -it vault-0 -n security -- vault secrets list

# List auth methods
kubectl exec -it vault-0 -n security -- vault auth list

# List policies
kubectl exec -it vault-0 -n security -- vault policy list

# Access UI
# vault.k8s.darktang3nt.cloud (via Twingate)
```

---

## Auto-Unseal Verification

Test that AWS KMS auto-unseal works:

```bash
# delete vault pod — simulates reboot
kubectl delete pod vault-0 -n security

# watch it come back
kubectl get pods -n security -w

# check it auto-unsealed (Sealed: false)
kubectl exec -it vault-0 -n security -- vault status
```

If `Sealed: false` after restart without manual unseal — KMS is working ✅
