# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 212.35 ± 0.94 | 213.82 ± 1.64 | -0.69% | 17.83 ± 0.07 | 17.58 ± 0.06 | +1.43% |
| 256 | 194.89 ± 0.70 | 210.03 ± 1.50 | -7.21% | 16.80 ± 0.03 | 16.02 ± 0.07 | +4.87% |
| 512 | 158.88 ± 0.91 | 189.14 ± 1.28 | -16.00% | 15.12 ± 0.06 | 14.16 ± 0.04 | +6.73% |
| 1024 | 106.33 ± 0.50 | 158.94 ± 1.05 | -33.10% | 12.36 ± 0.02 | 10.02 ± 0.04 | +23.31% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
