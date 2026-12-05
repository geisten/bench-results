# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 117.38 ± 0.31 | 127.36 ± 2.53 | -7.83% | 13.67 ± 0.04 | 11.84 ± 0.11 | +15.40% |
| 256 | 109.87 ± 0.65 | 107.16 ± 6.11 | +2.53% | 13.73 ± 0.07 | 12.13 ± 0.13 | +13.21% |
| 512 | 105.54 ± 0.29 | 96.65 ± 0.55 | +9.20% | 13.61 ± 0.06 | 11.59 ± 0.08 | +17.39% |
| 1024 | 100.47 ± 0.23 | 94.45 ± 0.13 | +6.37% | 13.32 ± 0.04 | 11.32 ± 0.02 | +17.69% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
