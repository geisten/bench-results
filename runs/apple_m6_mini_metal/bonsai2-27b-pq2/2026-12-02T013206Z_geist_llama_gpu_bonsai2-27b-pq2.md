# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `82099357204d`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 279.79 ± 0.56 | 234.24 ± 0.35 | +19.45% | 18.80 ± 0.01 | 15.74 ± 0.02 | +19.37% |
| 256 | 278.97 ± 0.37 | 235.91 ± 0.39 | +18.25% | 18.76 ± 0.01 | 15.67 ± 0.05 | +19.72% |
| 512 | 278.55 ± 0.20 | 232.21 ± 0.25 | +19.95% | 18.72 ± 0.01 | 15.64 ± 0.03 | +19.69% |
| 1024 | 285.00 ± 0.12 | 230.72 ± 0.18 | +23.53% | 18.59 ± 0.01 | 15.59 ± 0.01 | +19.22% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
