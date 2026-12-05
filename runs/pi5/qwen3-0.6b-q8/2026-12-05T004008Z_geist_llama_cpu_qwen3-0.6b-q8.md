# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 211.18 ± 1.34 | 213.36 ± 2.52 | -1.02% | 17.76 ± 0.11 | 17.59 ± 0.05 | +0.93% |
| 256 | 193.57 ± 1.62 | 210.65 ± 0.96 | -8.11% | 16.72 ± 0.07 | 15.92 ± 0.06 | +5.07% |
| 512 | 158.52 ± 0.50 | 188.32 ± 0.69 | -15.83% | 15.04 ± 0.07 | 14.19 ± 0.11 | +6.00% |
| 1024 | 106.08 ± 0.65 | 157.75 ± 0.55 | -32.75% | 12.17 ± 0.22 | 10.05 ± 0.04 | +21.07% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
