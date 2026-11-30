# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 209.92 ± 1.99 | 209.21 ± 2.50 | +0.34% | 17.65 ± 0.07 | 17.23 ± 0.08 | +2.46% |
| 256 | 193.63 ± 0.68 | 203.64 ± 4.41 | -4.91% | 16.69 ± 0.04 | 15.64 ± 0.05 | +6.71% |
| 512 | 158.52 ± 0.39 | 187.39 ± 0.63 | -15.41% | 14.92 ± 0.07 | 14.00 ± 0.09 | +6.60% |
| 1024 | 106.59 ± 0.34 | 156.17 ± 0.38 | -31.75% | 12.03 ± 0.04 | 9.91 ± 0.04 | +21.35% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
