# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `f684c76f66b1`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 280.70 ± 0.61 | 235.42 ± 0.61 | +19.23% | 19.00 ± 0.02 | 15.96 ± 0.05 | +19.09% |
| 256 | 279.95 ± 0.30 | 237.05 ± 0.16 | +18.10% | 18.98 ± 0.01 | 15.95 ± 0.05 | +19.03% |
| 512 | 280.21 ± 0.19 | 234.16 ± 0.24 | +19.67% | 18.93 ± 0.01 | 15.87 ± 0.05 | +19.33% |
| 1024 | 286.36 ± 0.16 | 232.61 ± 0.11 | +23.11% | 18.79 ± 0.02 | 15.80 ± 0.05 | +18.96% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
