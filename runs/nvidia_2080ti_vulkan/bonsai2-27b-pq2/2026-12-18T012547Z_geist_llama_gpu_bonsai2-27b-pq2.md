# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `299026f6d526`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 573.61 ± 1.21 | 518.64 ± 5.78 | +10.60% | 40.52 ± 0.05 | 29.25 ± 0.04 | +38.51% |
| 256 | 590.51 ± 1.23 | 536.07 ± 4.92 | +10.16% | 40.36 ± 0.06 | 29.04 ± 0.07 | +39.00% |
| 512 | 631.24 ± 1.90 | 548.21 ± 5.01 | +15.14% | 39.99 ± 0.08 | 29.15 ± 0.08 | +37.17% |
| 1024 | 623.78 ± 0.90 | 544.67 ± 5.35 | +14.52% | 39.63 ± 0.08 | 29.40 ± 0.08 | +34.79% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
