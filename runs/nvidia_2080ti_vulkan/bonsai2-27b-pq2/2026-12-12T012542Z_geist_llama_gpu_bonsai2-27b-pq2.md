# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `344d1084dd8f`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 576.21 ± 1.85 | 517.90 ± 5.67 | +11.26% | 40.56 ± 0.06 | 29.30 ± 0.03 | +38.44% |
| 256 | 590.87 ± 1.70 | 536.68 ± 4.71 | +10.10% | 40.37 ± 0.03 | 29.26 ± 0.05 | +37.97% |
| 512 | 633.29 ± 2.58 | 550.23 ± 4.76 | +15.10% | 40.04 ± 0.09 | 29.49 ± 0.07 | +35.77% |
| 1024 | 625.91 ± 1.41 | 542.21 ± 4.39 | +15.44% | 39.75 ± 0.09 | 29.23 ± 0.10 | +35.98% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
