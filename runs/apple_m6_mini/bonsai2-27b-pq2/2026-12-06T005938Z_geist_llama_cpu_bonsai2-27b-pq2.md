# Current CPU head-to-head: geist vs llama.cpp

Model: `Ternary-Bonsai-2-27B-PQ2_0.gguf` (`3907dc1658db1f78a9826bf8d5bcb8dc65db0d466388937af57f2294fae62ec1`)

geist `84e3468b5020`; llama.cpp `adfffbe41b2c`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 33.50 ± 0.06 | 21.48 ± 0.02 | +55.95% | 13.22 ± 0.02 | 0.78 ± 0.00 | +1588.51% |
| 256 | 33.41 ± 0.02 | 27.84 ± 0.05 | +19.98% | 13.14 ± 0.02 | 0.78 ± 0.00 | +1579.96% |
| 512 | 33.20 ± 0.02 | 32.33 ± 0.07 | +2.69% | 12.99 ± 0.03 | 0.78 ± 0.00 | +1561.24% |
| 1024 | 32.76 ± 0.02 | 32.15 ± 0.06 | +1.90% | 12.64 ± 0.02 | 0.78 ± 0.00 | +1519.10% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
