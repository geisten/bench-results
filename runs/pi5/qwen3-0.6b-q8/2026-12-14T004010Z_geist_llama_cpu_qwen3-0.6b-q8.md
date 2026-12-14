# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `18b2a30cc883`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 212.11 ± 0.62 | 212.08 ± 4.06 | +0.01% | 17.66 ± 0.08 | 17.52 ± 0.16 | +0.81% |
| 256 | 194.42 ± 0.84 | 209.88 ± 2.06 | -7.37% | 16.78 ± 0.10 | 15.87 ± 0.13 | +5.74% |
| 512 | 158.46 ± 0.67 | 188.38 ± 1.71 | -15.89% | 15.07 ± 0.05 | 14.20 ± 0.05 | +6.13% |
| 1024 | 106.02 ± 0.35 | 157.74 ± 1.07 | -32.79% | 12.33 ± 0.04 | 10.01 ± 0.07 | +23.09% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
