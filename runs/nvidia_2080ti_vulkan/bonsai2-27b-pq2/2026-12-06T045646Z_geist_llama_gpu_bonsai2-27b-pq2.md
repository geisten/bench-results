# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `84e3468b5020`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 575.04 ± 1.13 | 518.49 ± 5.40 | +10.91% | 40.71 ± 0.12 | 29.20 ± 0.08 | +39.42% |
| 256 | 588.25 ± 1.51 | 536.26 ± 4.87 | +9.69% | 40.39 ± 0.08 | 29.52 ± 0.05 | +36.85% |
| 512 | 633.29 ± 1.14 | 549.64 ± 4.40 | +15.22% | 40.13 ± 0.03 | 29.73 ± 0.07 | +34.97% |
| 1024 | 625.13 ± 1.67 | 543.07 ± 4.74 | +15.11% | 39.75 ± 0.06 | 29.27 ± 0.04 | +35.82% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
