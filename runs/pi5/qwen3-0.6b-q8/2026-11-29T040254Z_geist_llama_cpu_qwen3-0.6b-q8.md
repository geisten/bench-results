# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 211.97 ± 0.59 | 215.19 ± 0.44 | -1.50% | 17.92 ± 0.07 | 17.70 ± 0.05 | +1.23% |
| 256 | 194.84 ± 0.90 | 209.67 ± 1.58 | -7.07% | 16.83 ± 0.05 | 16.00 ± 0.10 | +5.18% |
| 512 | 158.64 ± 0.38 | 187.91 ± 1.34 | -15.58% | 14.97 ± 0.03 | 14.17 ± 0.08 | +5.62% |
| 1024 | 107.25 ± 0.17 | 157.07 ± 0.89 | -31.71% | 12.05 ± 0.08 | 10.07 ± 0.02 | +19.64% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
