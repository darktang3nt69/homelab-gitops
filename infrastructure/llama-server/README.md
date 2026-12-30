# llama-server

Runs on thor's GTX 1050 Ti with a custom CUDA build, stored on thor at
`/opt/llama-cuda/<version>` and **not in git**. If thor is reinstalled, rebuild it
or go back to Vulkan.

Why custom: Pascal code in the official CUDA image is compiled by the driver at
runtime, which needs a newer driver than 550. This build targets the card directly.

Measured on 2026-12-30 (Qwen3.5 4B Q4_K_M, 3,074-token prompt):

| Backend | Read prompt | Write |
|---|---|---|
| Vulkan | 21-28 s | ~21.5 tok/s |
| CUDA | 9-10 s | ~19.6 tok/s |

## Rebuild

In a `nvidia/cuda:12.4.1-devel-ubuntu22.04` container on thor (about 20 minutes):

```bash
apt-get update && apt-get install -y cmake ninja-build git libssl-dev
git clone --depth 1 https://github.com/ggml-org/llama.cpp /src && cd /src
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DGGML_CUDA=ON \
  -DCMAKE_CUDA_ARCHITECTURES=61-real -DLLAMA_BUILD_TESTS=OFF -DLLAMA_BUILD_EXAMPLES=OFF
cmake --build build --target llama-server -j 4
```

Copy `build/bin/llama-server`, `build/bin/*.so*` and every CUDA, NCCL, OpenSSL and
OpenMP library that `ldd` lists into a new `/opt/llama-cuda/<version>` folder, then
update the `llama-bin` path in `llama-server.yaml`.

## Back to Vulkan

Use image `ghcr.io/ggml-org/llama.cpp:server-vulkan-b13810`, remove `command`,
`LD_LIBRARY_PATH` and the `llama-bin` volume, and set `NVIDIA_DRIVER_CAPABILITIES`
to `compute,utility,graphics`.
