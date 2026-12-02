# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 211.68 ± 0.86 | 213.69 ± 1.32 | -0.94% | 17.57 ± 0.06 | 17.56 ± 0.14 | +0.03% |
| 256 | 194.39 ± 0.87 | 207.43 ± 1.90 | -6.29% | 16.57 ± 0.07 | 15.83 ± 0.12 | +4.68% |
| 512 | 158.72 ± 0.54 | 188.13 ± 1.11 | -15.64% | 14.81 ± 0.08 | 14.21 ± 0.10 | +4.22% |
| 1024 | 106.14 ± 0.34 | 157.80 ± 0.45 | -32.74% | 12.00 ± 0.23 | 10.04 ± 0.05 | +19.53% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
