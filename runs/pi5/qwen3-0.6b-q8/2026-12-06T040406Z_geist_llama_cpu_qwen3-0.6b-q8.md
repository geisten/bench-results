# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 211.13 ± 0.66 | 209.65 ± 3.17 | +0.71% | 18.06 ± 0.09 | 17.30 ± 0.03 | +4.37% |
| 256 | 194.39 ± 0.20 | 207.39 ± 0.73 | -6.27% | 17.00 ± 0.07 | 15.69 ± 0.04 | +8.41% |
| 512 | 158.41 ± 0.34 | 186.44 ± 1.52 | -15.03% | 15.18 ± 0.02 | 13.91 ± 0.10 | +9.11% |
| 1024 | 106.75 ± 0.50 | 155.77 ± 0.62 | -31.47% | 12.13 ± 0.08 | 9.91 ± 0.08 | +22.46% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
