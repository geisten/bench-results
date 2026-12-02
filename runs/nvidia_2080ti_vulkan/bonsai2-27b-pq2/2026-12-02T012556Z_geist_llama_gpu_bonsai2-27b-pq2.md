# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `82099357204d`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 574.32 ± 2.04 | 515.32 ± 3.41 | +11.45% | 40.48 ± 0.12 | 28.76 ± 0.12 | +40.71% |
| 256 | 589.56 ± 2.50 | 536.53 ± 5.69 | +9.88% | 40.26 ± 0.14 | 29.42 ± 0.07 | +36.84% |
| 512 | 632.53 ± 4.20 | 544.13 ± 4.11 | +16.25% | 39.89 ± 0.08 | 29.38 ± 0.05 | +35.78% |
| 1024 | 623.45 ± 1.78 | 541.24 ± 4.38 | +15.19% | 39.59 ± 0.07 | 29.58 ± 0.07 | +33.84% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
