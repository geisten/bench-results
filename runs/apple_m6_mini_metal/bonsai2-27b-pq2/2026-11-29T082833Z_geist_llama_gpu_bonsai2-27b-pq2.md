# Current GPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `818f2c0509b2`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 280.27 ± 0.40 | 234.70 ± 0.53 | +19.42% | 18.94 ± 0.00 | 16.09 ± 0.01 | +17.67% |
| 256 | 279.43 ± 0.41 | 236.67 ± 0.17 | +18.07% | 18.90 ± 0.01 | 16.07 ± 0.01 | +17.62% |
| 512 | 279.25 ± 0.28 | 233.70 ± 0.23 | +19.49% | 18.86 ± 0.01 | 16.00 ± 0.00 | +17.91% |
| 1024 | 285.51 ± 0.10 | 231.83 ± 0.18 | +23.16% | 18.73 ± 0.01 | 15.94 ± 0.01 | +17.52% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
