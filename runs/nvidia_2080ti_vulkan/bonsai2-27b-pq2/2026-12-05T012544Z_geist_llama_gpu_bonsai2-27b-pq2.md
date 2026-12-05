# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `82099357204d`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 573.61 ± 2.11 | 517.85 ± 6.31 | +10.77% | 40.54 ± 0.21 | 29.09 ± 0.06 | +39.36% |
| 256 | 588.49 ± 1.46 | 531.24 ± 3.78 | +10.78% | 40.27 ± 0.13 | 29.24 ± 0.11 | +37.73% |
| 512 | 630.50 ± 2.11 | 546.73 ± 4.83 | +15.32% | 39.98 ± 0.12 | 29.52 ± 0.28 | +35.41% |
| 1024 | 622.76 ± 2.42 | 541.19 ± 5.21 | +15.07% | 39.55 ± 0.17 | 29.31 ± 0.15 | +34.93% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
