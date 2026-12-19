# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `299026f6d526`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 280.57 ± 0.46 | 235.13 ± 0.47 | +19.32% | 18.85 ± 0.01 | 15.65 ± 0.01 | +20.49% |
| 256 | 280.05 ± 0.46 | 236.80 ± 0.18 | +18.26% | 18.81 ± 0.02 | 15.63 ± 0.01 | +20.35% |
| 512 | 279.98 ± 0.24 | 234.13 ± 0.17 | +19.58% | 18.77 ± 0.01 | 15.56 ± 0.01 | +20.65% |
| 1024 | 286.16 ± 0.12 | 232.49 ± 0.17 | +23.09% | 18.63 ± 0.02 | 15.49 ± 0.01 | +20.29% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
