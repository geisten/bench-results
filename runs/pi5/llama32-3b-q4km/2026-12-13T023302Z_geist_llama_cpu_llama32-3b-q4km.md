# Current CPU head-to-head: geist vs llama.cpp

Model: `llama-3.2-3b-Q4_K_M.gguf` (`6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 24.63 ± 0.05 | 28.33 ± 0.19 | -13.04% | 5.33 ± 0.05 | 5.43 ± 0.03 | -1.74% |
| 256 | 24.24 ± 0.04 | 28.21 ± 0.19 | -14.04% | 5.15 ± 0.01 | 5.21 ± 0.07 | -1.05% |
| 512 | 23.34 ± 0.03 | 27.45 ± 0.24 | -14.94% | 4.88 ± 0.01 | 4.97 ± 0.04 | -1.89% |
| 1024 | 21.31 ± 0.05 | 26.17 ± 0.16 | -18.55% | 4.39 ± 0.00 | 4.05 ± 0.04 | +8.42% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
