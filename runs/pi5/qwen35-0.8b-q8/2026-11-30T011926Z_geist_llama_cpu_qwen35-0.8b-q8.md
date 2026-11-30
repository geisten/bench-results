# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 117.32 ± 0.38 | 126.51 ± 1.55 | -7.27% | 13.44 ± 0.03 | 12.19 ± 0.09 | +10.33% |
| 256 | 109.85 ± 0.47 | 103.87 ± 0.73 | +5.76% | 13.39 ± 0.04 | 12.11 ± 0.18 | +10.54% |
| 512 | 105.41 ± 0.33 | 96.40 ± 6.80 | +9.35% | 13.28 ± 0.10 | 11.65 ± 0.17 | +13.99% |
| 1024 | 100.42 ± 0.11 | 94.80 ± 0.60 | +5.92% | 13.10 ± 0.05 | 11.31 ± 0.07 | +15.79% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
