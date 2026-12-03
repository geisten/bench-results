# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `82099357204d`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 279.65 ± 0.37 | 234.52 ± 0.31 | +19.24% | 18.78 ± 0.01 | 15.72 ± 0.00 | +19.46% |
| 256 | 278.69 ± 0.33 | 235.73 ± 0.15 | +18.23% | 18.74 ± 0.02 | 15.70 ± 0.01 | +19.34% |
| 512 | 278.30 ± 0.31 | 232.17 ± 0.30 | +19.87% | 18.68 ± 0.02 | 15.63 ± 0.00 | +19.52% |
| 1024 | 284.84 ± 0.23 | 230.76 ± 0.20 | +23.43% | 18.56 ± 0.02 | 15.57 ± 0.00 | +19.23% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
