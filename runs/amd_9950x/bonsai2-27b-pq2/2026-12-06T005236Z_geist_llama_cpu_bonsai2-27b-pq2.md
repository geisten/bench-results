# Current CPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `84e3468b5020`; llama.cpp `adfffbe41b2c`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 81.28 ± 0.82 | 53.59 ± 0.25 | +51.66% | 9.56 ± 0.02 | 8.33 ± 0.01 | +14.73% |
| 256 | 80.72 ± 0.36 | 53.81 ± 0.11 | +50.00% | 9.55 ± 0.02 | 8.31 ± 0.04 | +14.89% |
| 512 | 80.46 ± 0.36 | 53.26 ± 0.15 | +51.08% | 9.53 ± 0.02 | 8.29 ± 0.02 | +14.95% |
| 1024 | 80.27 ± 0.30 | 52.75 ± 0.24 | +52.16% | 9.47 ± 0.04 | 8.24 ± 0.03 | +14.99% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
