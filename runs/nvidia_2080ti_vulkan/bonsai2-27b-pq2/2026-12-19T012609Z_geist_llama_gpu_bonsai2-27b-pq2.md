# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `299026f6d526`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 574.51 ± 1.44 | 517.40 ± 6.03 | +11.04% | 40.54 ± 0.05 | 29.23 ± 0.05 | +38.70% |
| 256 | 590.42 ± 1.60 | 535.87 ± 5.29 | +10.18% | 40.36 ± 0.07 | 29.00 ± 0.07 | +39.20% |
| 512 | 632.42 ± 1.72 | 546.97 ± 4.35 | +15.62% | 40.02 ± 0.07 | 29.23 ± 0.08 | +36.92% |
| 1024 | 624.78 ± 1.82 | 545.08 ± 5.10 | +14.62% | 39.68 ± 0.12 | 29.41 ± 0.06 | +34.91% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
