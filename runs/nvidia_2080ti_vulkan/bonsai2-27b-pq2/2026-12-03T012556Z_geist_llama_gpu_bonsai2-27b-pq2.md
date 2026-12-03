# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `82099357204d`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 573.39 ± 2.32 | 513.84 ± 6.15 | +11.59% | 40.46 ± 0.10 | 28.70 ± 0.06 | +40.97% |
| 256 | 589.29 ± 4.20 | 531.78 ± 4.51 | +10.81% | 40.29 ± 0.07 | 29.38 ± 0.06 | +37.11% |
| 512 | 631.23 ± 2.31 | 543.22 ± 4.38 | +16.20% | 40.04 ± 0.17 | 29.37 ± 0.06 | +36.30% |
| 1024 | 623.04 ± 2.63 | 540.77 ± 4.76 | +15.22% | 39.69 ± 0.11 | 29.56 ± 0.10 | +34.25% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
