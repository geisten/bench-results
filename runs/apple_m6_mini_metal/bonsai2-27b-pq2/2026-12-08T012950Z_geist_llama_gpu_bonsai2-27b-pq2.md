# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `84e3468b5020`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 280.49 ± 0.25 | 235.14 ± 0.61 | +19.28% | 18.89 ± 0.01 | 15.72 ± 0.01 | +20.13% |
| 256 | 279.67 ± 0.15 | 236.70 ± 0.22 | +18.15% | 18.86 ± 0.01 | 15.70 ± 0.01 | +20.07% |
| 512 | 280.04 ± 0.26 | 234.01 ± 0.20 | +19.67% | 18.81 ± 0.00 | 15.63 ± 0.01 | +20.35% |
| 1024 | 286.25 ± 0.09 | 232.70 ± 0.14 | +23.02% | 18.68 ± 0.01 | 15.57 ± 0.00 | +19.96% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
