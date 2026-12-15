# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 211.02 ± 0.63 | 202.83 ± 1.12 | +4.03% | 17.74 ± 0.04 | 16.54 ± 0.09 | +7.22% |
| 256 | 194.35 ± 0.33 | 194.03 ± 2.05 | +0.17% | 16.76 ± 0.06 | 14.92 ± 0.17 | +12.33% |
| 512 | 158.76 ± 0.33 | 177.11 ± 1.56 | -10.36% | 15.09 ± 0.03 | 13.47 ± 0.10 | +11.97% |
| 1024 | 106.86 ± 0.47 | 150.19 ± 0.69 | -28.85% | 12.31 ± 0.03 | 9.58 ± 0.04 | +28.49% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
