# Current CPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `818f2c0509b2`; llama.cpp `adfffbe41b2c`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 79.90 ± 0.27 | 53.23 ± 0.30 | +50.10% | 9.48 ± 0.02 | 8.32 ± 0.02 | +13.84% |
| 256 | 79.45 ± 0.58 | 53.38 ± 0.31 | +48.82% | 9.47 ± 0.02 | 8.26 ± 0.03 | +14.65% |
| 512 | 79.70 ± 0.32 | 52.87 ± 0.36 | +50.76% | 9.43 ± 0.02 | 8.24 ± 0.02 | +14.46% |
| 1024 | 79.20 ± 0.20 | 52.48 ± 0.13 | +50.91% | 9.40 ± 0.02 | 8.22 ± 0.04 | +14.24% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
