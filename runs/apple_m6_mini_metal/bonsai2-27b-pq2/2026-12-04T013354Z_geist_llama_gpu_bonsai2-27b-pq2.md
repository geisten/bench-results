# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `82099357204d`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 279.63 ± 0.31 | 234.37 ± 0.24 | +19.31% | 18.75 ± 0.03 | 15.71 ± 0.01 | +19.39% |
| 256 | 278.39 ± 0.45 | 235.79 ± 0.13 | +18.07% | 18.73 ± 0.01 | 15.69 ± 0.01 | +19.42% |
| 512 | 278.42 ± 0.33 | 232.25 ± 0.22 | +19.88% | 18.69 ± 0.01 | 15.62 ± 0.01 | +19.63% |
| 1024 | 284.78 ± 0.11 | 230.86 ± 0.12 | +23.36% | 18.56 ± 0.01 | 15.55 ± 0.01 | +19.40% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
