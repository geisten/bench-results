# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `82099357204d`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 574.29 ± 4.49 | 513.07 ± 6.56 | +11.93% | 40.46 ± 0.14 | 28.73 ± 0.08 | +40.80% |
| 256 | 589.62 ± 2.18 | 535.08 ± 4.80 | +10.19% | 40.33 ± 0.13 | 29.46 ± 0.06 | +36.92% |
| 512 | 631.61 ± 2.87 | 545.00 ± 4.91 | +15.89% | 39.94 ± 0.07 | 29.36 ± 0.07 | +36.05% |
| 1024 | 624.39 ± 1.94 | 540.86 ± 5.18 | +15.44% | 39.62 ± 0.15 | 29.59 ± 0.07 | +33.89% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
