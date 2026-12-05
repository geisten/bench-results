# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `82099357204d`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 279.70 ± 0.28 | 234.37 ± 0.32 | +19.34% | 18.75 ± 0.01 | 15.67 ± 0.01 | +19.66% |
| 256 | 278.72 ± 0.25 | 235.85 ± 0.17 | +18.18% | 18.72 ± 0.01 | 15.66 ± 0.01 | +19.56% |
| 512 | 278.39 ± 0.15 | 232.45 ± 0.32 | +19.76% | 18.67 ± 0.01 | 15.59 ± 0.01 | +19.80% |
| 1024 | 284.92 ± 0.15 | 230.76 ± 0.23 | +23.47% | 18.54 ± 0.01 | 15.52 ± 0.01 | +19.46% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
