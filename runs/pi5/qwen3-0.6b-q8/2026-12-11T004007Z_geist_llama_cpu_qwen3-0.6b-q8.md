# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `ba497de157ee`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 210.97 ± 1.33 | 215.19 ± 0.70 | -1.96% | 17.36 ± 0.07 | 17.50 ± 0.07 | -0.76% |
| 256 | 193.42 ± 1.25 | 209.78 ± 1.72 | -7.79% | 16.33 ± 0.04 | 15.84 ± 0.12 | +3.08% |
| 512 | 158.26 ± 0.57 | 187.31 ± 1.21 | -15.51% | 14.69 ± 0.05 | 14.18 ± 0.03 | +3.59% |
| 1024 | 105.93 ± 0.54 | 156.78 ± 0.58 | -32.43% | 11.88 ± 0.06 | 9.97 ± 0.04 | +19.12% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
