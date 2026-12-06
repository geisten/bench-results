# Current CPU head-to-head: geist vs llama.cpp

Model: `llama-3.2-3b-Q4_K_M.gguf` (`6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 24.59 ± 0.06 | 27.95 ± 0.13 | -12.02% | 5.33 ± 0.10 | 5.34 ± 0.06 | -0.22% |
| 256 | 24.16 ± 0.05 | 28.20 ± 0.23 | -14.33% | 5.17 ± 0.01 | 5.16 ± 0.05 | +0.06% |
| 512 | 23.28 ± 0.02 | 27.33 ± 0.23 | -14.83% | 4.88 ± 0.01 | 4.88 ± 0.06 | +0.05% |
| 1024 | 21.27 ± 0.03 | 26.34 ± 0.17 | -19.25% | 4.38 ± 0.01 | 4.02 ± 0.03 | +8.99% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
