# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `ba497de157ee`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 573.07 ± 2.24 | 516.83 ± 5.65 | +10.88% | 40.50 ± 0.06 | 29.22 ± 0.05 | +38.58% |
| 256 | 589.33 ± 1.02 | 534.42 ± 5.00 | +10.27% | 40.33 ± 0.12 | 29.16 ± 0.08 | +38.29% |
| 512 | 631.49 ± 2.24 | 548.29 ± 5.08 | +15.17% | 39.97 ± 0.05 | 29.32 ± 0.10 | +36.33% |
| 1024 | 623.59 ± 1.07 | 541.61 ± 4.79 | +15.14% | 39.58 ± 0.07 | 29.16 ± 0.12 | +35.74% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
