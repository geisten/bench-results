# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `818f2c0509b2`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 573.81 ± 1.99 | 517.39 ± 4.72 | +10.90% | 40.54 ± 0.18 | 28.73 ± 0.09 | +41.10% |
| 256 | 589.54 ± 4.17 | 531.87 ± 3.70 | +10.84% | 40.37 ± 0.15 | 29.43 ± 0.05 | +37.18% |
| 512 | 630.73 ± 2.31 | 545.30 ± 4.30 | +15.67% | 40.00 ± 0.20 | 29.41 ± 0.05 | +36.01% |
| 1024 | 625.70 ± 3.43 | 541.98 ± 5.46 | +15.45% | 39.58 ± 0.04 | 29.62 ± 0.09 | +33.63% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
