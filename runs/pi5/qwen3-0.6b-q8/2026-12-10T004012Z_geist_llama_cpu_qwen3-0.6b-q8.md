# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 209.83 ± 0.67 | 208.02 ± 2.06 | +0.87% | 16.84 ± 0.11 | 16.58 ± 0.17 | +1.55% |
| 256 | 193.26 ± 0.86 | 204.97 ± 0.91 | -5.71% | 15.95 ± 0.07 | 15.13 ± 0.17 | +5.44% |
| 512 | 157.57 ± 0.85 | 182.90 ± 2.26 | -13.85% | 14.33 ± 0.08 | 13.54 ± 0.10 | +5.88% |
| 1024 | 106.48 ± 0.55 | 154.61 ± 0.67 | -31.13% | 11.50 ± 0.12 | 9.59 ± 0.08 | +19.92% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
