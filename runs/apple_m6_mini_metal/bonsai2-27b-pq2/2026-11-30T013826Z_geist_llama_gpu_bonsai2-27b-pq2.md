# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `82099357204d`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 279.92 ± 0.23 | 234.37 ± 0.19 | +19.44% | 18.78 ± 0.03 | 15.77 ± 0.02 | +19.04% |
| 256 | 278.71 ± 0.43 | 236.06 ± 0.21 | +18.07% | 18.67 ± 0.06 | 15.75 ± 0.01 | +18.53% |
| 512 | 278.88 ± 0.24 | 232.40 ± 0.23 | +20.00% | 18.70 ± 0.02 | 15.69 ± 0.01 | +19.16% |
| 1024 | 284.94 ± 0.18 | 230.69 ± 0.20 | +23.52% | 18.56 ± 0.03 | 15.62 ± 0.01 | +18.85% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
