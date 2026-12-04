# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 210.08 ± 2.25 | 208.55 ± 5.57 | +0.73% | 17.38 ± 0.06 | 17.34 ± 0.07 | +0.25% |
| 256 | 193.81 ± 1.19 | 206.31 ± 1.84 | -6.06% | 16.46 ± 0.05 | 15.75 ± 0.02 | +4.50% |
| 512 | 158.65 ± 0.61 | 186.96 ± 0.77 | -15.14% | 14.73 ± 0.10 | 14.02 ± 0.07 | +5.05% |
| 1024 | 106.79 ± 0.46 | 156.25 ± 0.56 | -31.66% | 11.86 ± 0.15 | 9.92 ± 0.05 | +19.53% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
