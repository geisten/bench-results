# Current CPU head-to-head: geist vs llama.cpp

Model: `llama-3.2-3b-Q4_K_M.gguf` (`6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 249.58 ± 0.23 | 213.45 ± 0.12 | +16.93% | 53.80 ± 0.07 | 56.98 ± 0.06 | -5.59% |
| 256 | 245.19 ± 0.23 | 213.01 ± 0.11 | +15.11% | 52.28 ± 0.07 | 53.01 ± 0.12 | -1.38% |
| 512 | 235.66 ± 0.13 | 211.20 ± 0.37 | +11.58% | 49.45 ± 0.06 | 49.93 ± 0.12 | -0.97% |
| 1024 | 217.55 ± 0.14 | 202.02 ± 0.80 | +7.69% | 44.32 ± 0.09 | 44.27 ± 0.11 | +0.10% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
