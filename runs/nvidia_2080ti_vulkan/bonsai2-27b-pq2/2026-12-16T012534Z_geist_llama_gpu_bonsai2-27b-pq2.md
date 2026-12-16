# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `f684c76f66b1`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 574.94 ± 1.50 | 519.00 ± 5.93 | +10.78% | 40.55 ± 0.03 | 29.26 ± 0.05 | +38.56% |
| 256 | 590.68 ± 0.74 | 536.91 ± 5.44 | +10.01% | 40.39 ± 0.02 | 29.07 ± 0.04 | +38.96% |
| 512 | 634.41 ± 2.81 | 548.83 ± 4.74 | +15.59% | 40.03 ± 0.04 | 29.30 ± 0.06 | +36.60% |
| 1024 | 625.80 ± 1.41 | 544.95 ± 4.89 | +14.84% | 39.77 ± 0.04 | 29.40 ± 0.10 | +35.26% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
