# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `18b2a30cc883`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 574.67 ± 1.52 | 517.53 ± 5.19 | +11.04% | 40.60 ± 0.11 | 29.26 ± 0.06 | +38.72% |
| 256 | 588.13 ± 1.18 | 536.75 ± 5.11 | +9.57% | 40.28 ± 0.10 | 28.97 ± 0.06 | +39.04% |
| 512 | 633.17 ± 1.00 | 548.56 ± 4.74 | +15.43% | 40.02 ± 0.03 | 29.27 ± 0.06 | +36.76% |
| 1024 | 625.17 ± 1.39 | 545.06 ± 5.52 | +14.70% | 39.65 ± 0.07 | 29.45 ± 0.03 | +34.64% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
