# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `344d1084dd8f`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 281.60 ± 0.29 | 235.81 ± 0.42 | +19.42% | 19.14 ± 0.01 | 16.31 ± 0.01 | +17.38% |
| 256 | 280.78 ± 0.09 | 237.74 ± 0.28 | +18.10% | 19.11 ± 0.00 | 16.28 ± 0.01 | +17.37% |
| 512 | 280.70 ± 0.16 | 235.42 ± 0.39 | +19.23% | 19.06 ± 0.00 | 16.20 ± 0.01 | +17.65% |
| 1024 | 286.87 ± 0.06 | 233.75 ± 0.14 | +22.73% | 18.93 ± 0.01 | 16.13 ± 0.01 | +17.32% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
