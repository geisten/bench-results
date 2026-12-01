# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `82099357204d`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 573.49 ± 2.81 | 517.44 ± 6.20 | +10.83% | 40.52 ± 0.18 | 28.73 ± 0.06 | +41.04% |
| 256 | 589.78 ± 2.57 | 532.36 ± 3.53 | +10.79% | 40.33 ± 0.18 | 29.40 ± 0.06 | +37.19% |
| 512 | 630.55 ± 3.75 | 545.36 ± 4.35 | +15.62% | 40.00 ± 0.12 | 29.38 ± 0.07 | +36.13% |
| 1024 | 623.22 ± 2.64 | 541.08 ± 5.69 | +15.18% | 39.67 ± 0.12 | 29.60 ± 0.07 | +34.01% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
