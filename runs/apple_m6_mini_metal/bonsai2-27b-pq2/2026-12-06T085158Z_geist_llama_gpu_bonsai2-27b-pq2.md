# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `84e3468b5020`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 280.26 ± 0.47 | 234.31 ± 0.44 | +19.61% | 18.97 ± 0.01 | 16.16 ± 0.01 | +17.35% |
| 256 | 279.43 ± 0.23 | 236.59 ± 0.26 | +18.10% | 18.94 ± 0.01 | 16.16 ± 0.00 | +17.23% |
| 512 | 279.14 ± 0.17 | 233.50 ± 0.48 | +19.55% | 18.89 ± 0.01 | 16.07 ± 0.01 | +17.51% |
| 1024 | 285.19 ± 0.12 | 231.85 ± 0.15 | +23.01% | 18.76 ± 0.01 | 16.01 ± 0.00 | +17.19% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
