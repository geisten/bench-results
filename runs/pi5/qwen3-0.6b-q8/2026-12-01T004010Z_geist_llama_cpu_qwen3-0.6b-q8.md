# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 212.17 ± 0.63 | 215.65 ± 0.83 | -1.61% | 17.51 ± 0.10 | 17.57 ± 0.13 | -0.33% |
| 256 | 194.85 ± 0.37 | 210.83 ± 0.76 | -7.58% | 16.53 ± 0.04 | 15.92 ± 0.13 | +3.81% |
| 512 | 159.05 ± 0.38 | 187.99 ± 1.72 | -15.40% | 14.80 ± 0.02 | 14.11 ± 0.06 | +4.83% |
| 1024 | 107.07 ± 0.78 | 157.40 ± 0.86 | -31.97% | 12.08 ± 0.06 | 10.03 ± 0.04 | +20.54% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
