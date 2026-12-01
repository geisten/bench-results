# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `82099357204d`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 279.74 ± 0.23 | 234.58 ± 0.37 | +19.25% | 18.82 ± 0.01 | 15.81 ± 0.01 | +18.99% |
| 256 | 278.52 ± 0.40 | 235.96 ± 0.20 | +18.04% | 18.78 ± 0.01 | 15.79 ± 0.00 | +18.93% |
| 512 | 278.63 ± 0.11 | 232.52 ± 0.27 | +19.83% | 18.74 ± 0.01 | 15.73 ± 0.00 | +19.14% |
| 1024 | 284.93 ± 0.11 | 231.10 ± 0.17 | +23.29% | 18.61 ± 0.01 | 15.66 ± 0.00 | +18.84% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
