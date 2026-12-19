# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 209.65 ± 2.08 | 207.58 ± 4.71 | +1.00% | 17.26 ± 0.07 | 17.22 ± 0.10 | +0.22% |
| 256 | 194.71 ± 0.71 | 202.88 ± 1.11 | -4.02% | 16.25 ± 0.07 | 15.80 ± 0.19 | +2.82% |
| 512 | 158.14 ± 0.37 | 183.08 ± 0.44 | -13.62% | 14.57 ± 0.01 | 14.00 ± 0.06 | +4.07% |
| 1024 | 106.26 ± 0.79 | 154.36 ± 0.85 | -31.16% | 11.72 ± 0.12 | 9.88 ± 0.02 | +18.62% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
