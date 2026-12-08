# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 211.79 ± 0.80 | 209.03 ± 0.99 | +1.32% | 17.66 ± 0.08 | 17.24 ± 0.05 | +2.46% |
| 256 | 194.59 ± 0.46 | 201.96 ± 2.42 | -3.65% | 16.72 ± 0.04 | 15.78 ± 0.13 | +5.96% |
| 512 | 158.96 ± 0.31 | 184.62 ± 0.43 | -13.90% | 14.92 ± 0.04 | 13.98 ± 0.06 | +6.75% |
| 1024 | 107.22 ± 0.48 | 153.66 ± 0.91 | -30.23% | 12.08 ± 0.02 | 9.90 ± 0.06 | +22.09% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
