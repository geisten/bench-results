# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `f684c76f66b1`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 280.50 ± 0.57 | 235.18 ± 0.63 | +19.27% | 18.87 ± 0.01 | 15.68 ± 0.01 | +20.33% |
| 256 | 279.75 ± 0.48 | 236.87 ± 0.17 | +18.10% | 18.84 ± 0.01 | 15.66 ± 0.00 | +20.27% |
| 512 | 279.84 ± 0.17 | 233.73 ± 0.26 | +19.73% | 18.78 ± 0.01 | 15.59 ± 0.01 | +20.48% |
| 1024 | 286.46 ± 0.08 | 232.74 ± 0.12 | +23.09% | 18.66 ± 0.01 | 15.52 ± 0.01 | +20.23% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
