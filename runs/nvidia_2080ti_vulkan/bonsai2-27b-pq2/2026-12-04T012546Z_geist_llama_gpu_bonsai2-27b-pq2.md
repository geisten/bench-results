# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `82099357204d`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 573.78 ± 3.43 | 518.55 ± 5.94 | +10.65% | 40.49 ± 0.19 | 29.13 ± 0.05 | +39.03% |
| 256 | 589.02 ± 1.11 | 531.23 ± 2.32 | +10.88% | 40.29 ± 0.14 | 29.22 ± 0.14 | +37.89% |
| 512 | 630.79 ± 4.65 | 547.82 ± 5.67 | +15.15% | 40.05 ± 0.15 | 29.51 ± 0.27 | +35.71% |
| 1024 | 621.18 ± 2.05 | 542.46 ± 5.33 | +14.51% | 39.71 ± 0.16 | 29.30 ± 0.12 | +35.56% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
