# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `ba497de157ee`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 280.36 ± 0.31 | 235.20 ± 0.43 | +19.20% | 18.87 ± 0.00 | 15.68 ± 0.01 | +20.33% |
| 256 | 279.67 ± 0.49 | 236.80 ± 0.30 | +18.10% | 18.83 ± 0.01 | 15.67 ± 0.01 | +20.21% |
| 512 | 279.89 ± 0.20 | 234.28 ± 0.21 | +19.47% | 18.78 ± 0.01 | 15.59 ± 0.01 | +20.47% |
| 1024 | 286.45 ± 0.19 | 232.44 ± 0.18 | +23.23% | 18.65 ± 0.02 | 15.52 ± 0.01 | +20.15% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
