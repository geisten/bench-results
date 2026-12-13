# Current CPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `344d1084dd8f`; llama.cpp `adfffbe41b2c`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 81.66 ± 1.43 | 53.84 ± 0.11 | +51.66% | 9.59 ± 0.01 | 8.38 ± 0.01 | +14.39% |
| 256 | 81.16 ± 0.75 | 54.08 ± 0.11 | +50.07% | 9.59 ± 0.01 | 8.32 ± 0.02 | +15.16% |
| 512 | 81.19 ± 0.86 | 53.11 ± 0.36 | +52.89% | 9.55 ± 0.05 | 8.31 ± 0.01 | +14.93% |
| 1024 | 80.62 ± 0.56 | 52.70 ± 0.35 | +52.99% | 9.50 ± 0.03 | 8.27 ± 0.01 | +14.81% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
