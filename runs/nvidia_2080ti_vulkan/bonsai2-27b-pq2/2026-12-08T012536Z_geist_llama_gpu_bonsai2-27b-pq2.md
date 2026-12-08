# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `84e3468b5020`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 574.92 ± 0.58 | 516.90 ± 4.04 | +11.22% | 40.60 ± 0.08 | 29.30 ± 0.08 | +38.57% |
| 256 | 587.31 ± 0.85 | 536.07 ± 5.09 | +9.56% | 40.31 ± 0.06 | 29.04 ± 0.06 | +38.81% |
| 512 | 633.10 ± 0.78 | 549.72 ± 3.74 | +15.17% | 40.04 ± 0.03 | 29.51 ± 0.05 | +35.66% |
| 1024 | 624.98 ± 0.95 | 544.05 ± 4.80 | +14.88% | 39.67 ± 0.05 | 29.23 ± 0.07 | +35.72% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
