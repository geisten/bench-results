# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `344d1084dd8f`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 575.26 ± 1.66 | 517.89 ± 4.89 | +11.08% | 40.55 ± 0.04 | 29.29 ± 0.07 | +38.44% |
| 256 | 591.19 ± 1.00 | 536.61 ± 5.19 | +10.17% | 40.39 ± 0.04 | 29.23 ± 0.08 | +38.16% |
| 512 | 634.54 ± 3.13 | 549.24 ± 4.95 | +15.53% | 40.06 ± 0.05 | 29.50 ± 0.06 | +35.77% |
| 1024 | 625.93 ± 1.61 | 543.44 ± 4.31 | +15.18% | 39.77 ± 0.06 | 29.27 ± 0.09 | +35.90% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
