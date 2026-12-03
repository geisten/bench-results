# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 211.30 ± 0.49 | 211.94 ± 1.48 | -0.30% | 17.83 ± 0.08 | 17.24 ± 0.07 | +3.44% |
| 256 | 194.21 ± 0.53 | 208.09 ± 0.98 | -6.67% | 16.80 ± 0.03 | 15.61 ± 0.09 | +7.61% |
| 512 | 158.34 ± 0.52 | 187.13 ± 1.83 | -15.39% | 15.03 ± 0.02 | 14.02 ± 0.06 | +7.19% |
| 1024 | 106.37 ± 0.24 | 157.12 ± 0.88 | -32.30% | 12.05 ± 0.03 | 9.89 ± 0.03 | +21.84% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
