# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 210.25 ± 1.47 | 205.93 ± 0.81 | +2.10% | 17.55 ± 0.08 | 16.73 ± 0.18 | +4.88% |
| 256 | 193.31 ± 1.26 | 198.09 ± 2.41 | -2.41% | 16.57 ± 0.05 | 15.29 ± 0.10 | +8.38% |
| 512 | 157.63 ± 1.12 | 180.54 ± 1.60 | -12.69% | 14.95 ± 0.03 | 13.63 ± 0.08 | +9.70% |
| 1024 | 106.73 ± 0.34 | 152.71 ± 0.51 | -30.11% | 12.22 ± 0.03 | 9.67 ± 0.12 | +26.32% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
