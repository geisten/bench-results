# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `344d1084dd8f`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 280.21 ± 0.62 | 235.59 ± 0.22 | +18.94% | 18.86 ± 0.01 | 15.62 ± 0.03 | +20.68% |
| 256 | 279.68 ± 0.58 | 237.01 ± 0.12 | +18.00% | 18.82 ± 0.01 | 15.60 ± 0.04 | +20.60% |
| 512 | 279.82 ± 0.10 | 233.94 ± 0.19 | +19.61% | 18.77 ± 0.01 | 15.56 ± 0.01 | +20.65% |
| 1024 | 286.34 ± 0.16 | 232.65 ± 0.07 | +23.08% | 18.66 ± 0.00 | 15.49 ± 0.02 | +20.43% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
