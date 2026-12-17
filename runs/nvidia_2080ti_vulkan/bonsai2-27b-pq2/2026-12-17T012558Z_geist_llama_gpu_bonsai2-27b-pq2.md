# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `f684c76f66b1`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 574.58 ± 1.32 | 516.77 ± 4.57 | +11.19% | 40.59 ± 0.10 | 29.26 ± 0.08 | +38.76% |
| 256 | 587.84 ± 1.57 | 536.15 ± 5.02 | +9.64% | 40.28 ± 0.06 | 28.97 ± 0.08 | +39.03% |
| 512 | 632.94 ± 0.56 | 548.11 ± 5.26 | +15.48% | 39.99 ± 0.04 | 29.30 ± 0.07 | +36.48% |
| 1024 | 624.97 ± 1.06 | 543.96 ± 5.29 | +14.89% | 39.63 ± 0.05 | 29.40 ± 0.06 | +34.82% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
