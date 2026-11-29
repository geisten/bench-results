# Current CPU head-to-head: geist vs llama.cpp

Model: `llama-3.2-3b-Q4_K_M.gguf` (`6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 24.55 ± 0.11 | 28.28 ± 0.14 | -13.19% | 5.37 ± 0.09 | 5.39 ± 0.10 | -0.43% |
| 256 | 24.13 ± 0.03 | 28.41 ± 0.07 | -15.05% | 5.16 ± 0.03 | 5.18 ± 0.03 | -0.40% |
| 512 | 23.26 ± 0.02 | 27.58 ± 0.12 | -15.69% | 4.89 ± 0.03 | 4.94 ± 0.04 | -1.03% |
| 1024 | 21.27 ± 0.04 | 26.52 ± 0.03 | -19.81% | 4.40 ± 0.02 | 4.08 ± 0.02 | +7.65% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
