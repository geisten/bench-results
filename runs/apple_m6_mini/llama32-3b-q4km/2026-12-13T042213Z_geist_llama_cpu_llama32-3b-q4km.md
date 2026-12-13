# Current CPU head-to-head: geist vs llama.cpp

Model: `llama-3.2-3b-Q4_K_M.gguf` (`6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 248.57 ± 0.14 | 213.49 ± 0.04 | +16.43% | 54.00 ± 0.05 | 57.79 ± 0.03 | -6.56% |
| 256 | 244.32 ± 0.17 | 212.94 ± 0.06 | +14.74% | 52.49 ± 0.01 | 53.69 ± 0.10 | -2.25% |
| 512 | 234.73 ± 0.05 | 208.79 ± 0.53 | +12.42% | 49.69 ± 0.03 | 51.08 ± 0.12 | -2.72% |
| 1024 | 216.96 ± 0.12 | 200.00 ± 0.65 | +8.48% | 44.54 ± 0.02 | 45.55 ± 0.23 | -2.21% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
