# Current CPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `344d1084dd8f`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 32.94 ± 0.03 | 21.63 ± 0.02 | +52.26% | 13.26 ± 0.02 | 0.78 ± 0.00 | +1597.97% |
| 256 | 32.81 ± 0.01 | 27.96 ± 0.03 | +17.36% | 13.20 ± 0.02 | 0.78 ± 0.00 | +1591.68% |
| 512 | 32.61 ± 0.02 | 32.22 ± 0.07 | +1.21% | 13.01 ± 0.01 | 0.78 ± 0.00 | +1568.63% |
| 1024 | 32.20 ± 0.01 | 32.10 ± 0.02 | +0.32% | 12.69 ± 0.02 | 0.78 ± 0.00 | +1529.13% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
