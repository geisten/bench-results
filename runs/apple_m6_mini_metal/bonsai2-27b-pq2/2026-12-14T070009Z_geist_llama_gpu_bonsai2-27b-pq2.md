# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `18b2a30cc883`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 280.86 ± 1.02 | 235.32 ± 0.20 | +19.35% | 19.07 ± 0.00 | 16.12 ± 0.01 | +18.33% |
| 256 | 279.73 ± 0.60 | 237.11 ± 0.40 | +17.98% | 19.03 ± 0.01 | 16.10 ± 0.00 | +18.23% |
| 512 | 280.13 ± 0.24 | 234.27 ± 0.27 | +19.58% | 18.98 ± 0.01 | 16.02 ± 0.00 | +18.50% |
| 1024 | 286.38 ± 0.23 | 232.61 ± 0.26 | +23.12% | 18.85 ± 0.01 | 15.96 ± 0.01 | +18.11% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
