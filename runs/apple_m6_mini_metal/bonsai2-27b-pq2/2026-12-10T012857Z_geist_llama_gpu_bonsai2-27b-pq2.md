# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `84e3468b5020`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 280.75 ± 0.34 | 235.15 ± 0.63 | +19.39% | 18.87 ± 0.01 | 15.68 ± 0.01 | +20.33% |
| 256 | 279.68 ± 0.24 | 236.85 ± 0.24 | +18.08% | 18.84 ± 0.01 | 15.67 ± 0.02 | +20.19% |
| 512 | 280.10 ± 0.06 | 234.33 ± 0.33 | +19.53% | 18.79 ± 0.01 | 15.61 ± 0.01 | +20.42% |
| 1024 | 286.43 ± 0.14 | 232.68 ± 0.28 | +23.10% | 18.67 ± 0.01 | 15.54 ± 0.01 | +20.15% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
