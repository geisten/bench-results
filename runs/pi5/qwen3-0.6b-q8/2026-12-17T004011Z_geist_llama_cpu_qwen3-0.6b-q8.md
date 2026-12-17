# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 211.56 ± 0.50 | 205.65 ± 4.79 | +2.88% | 17.24 ± 0.04 | 17.53 ± 0.08 | -1.68% |
| 256 | 193.00 ± 1.62 | 202.94 ± 1.86 | -4.90% | 16.31 ± 0.06 | 15.85 ± 0.12 | +2.94% |
| 512 | 158.35 ± 0.48 | 183.78 ± 2.77 | -13.84% | 14.68 ± 0.11 | 14.11 ± 0.10 | +4.03% |
| 1024 | 106.53 ± 0.35 | 151.15 ± 1.85 | -29.52% | 12.00 ± 0.10 | 9.92 ± 0.02 | +20.98% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
