# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `84e3468b5020`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 574.75 ± 2.48 | 518.14 ± 5.41 | +10.93% | 40.58 ± 0.08 | 29.25 ± 0.09 | +38.73% |
| 256 | 589.84 ± 1.07 | 536.42 ± 5.62 | +9.96% | 40.38 ± 0.06 | 29.24 ± 0.05 | +38.10% |
| 512 | 633.46 ± 3.32 | 548.31 ± 4.81 | +15.53% | 40.07 ± 0.14 | 29.21 ± 0.08 | +37.20% |
| 1024 | 623.76 ± 0.96 | 542.42 ± 5.26 | +15.00% | 39.66 ± 0.08 | 29.20 ± 0.02 | +35.82% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
