# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `f684c76f66b1`; llama.cpp `adfffbe41b2c`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 574.75 ± 1.33 | 517.22 ± 5.91 | +11.12% | 40.54 ± 0.04 | 29.21 ± 0.02 | +38.80% |
| 256 | 589.84 ± 1.21 | 535.77 ± 4.90 | +10.09% | 40.38 ± 0.10 | 29.04 ± 0.06 | +39.06% |
| 512 | 632.61 ± 1.23 | 548.74 ± 5.25 | +15.28% | 40.04 ± 0.05 | 29.24 ± 0.07 | +36.95% |
| 1024 | 624.97 ± 2.14 | 544.20 ± 4.88 | +14.84% | 39.73 ± 0.14 | 29.35 ± 0.12 | +35.37% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
