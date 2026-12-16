# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 209.11 ± 2.23 | 202.06 ± 0.40 | +3.49% | 17.08 ± 0.07 | 16.35 ± 0.09 | +4.44% |
| 256 | 193.47 ± 0.90 | 193.69 ± 3.09 | -0.11% | 16.08 ± 0.06 | 14.96 ± 0.05 | +7.45% |
| 512 | 157.50 ± 1.18 | 177.05 ± 0.68 | -11.04% | 14.57 ± 0.09 | 13.36 ± 0.06 | +9.01% |
| 1024 | 107.35 ± 0.84 | 149.38 ± 0.26 | -28.14% | 11.86 ± 0.18 | 9.52 ± 0.05 | +24.50% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
