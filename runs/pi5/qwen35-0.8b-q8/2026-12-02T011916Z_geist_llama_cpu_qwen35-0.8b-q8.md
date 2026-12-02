# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 117.62 ± 0.30 | 129.84 ± 1.91 | -9.41% | 13.58 ± 0.05 | 11.91 ± 0.09 | +13.99% |
| 256 | 110.39 ± 0.40 | 114.89 ± 0.44 | -3.91% | 13.50 ± 0.09 | 12.30 ± 0.08 | +9.76% |
| 512 | 105.52 ± 0.27 | 110.42 ± 0.79 | -4.44% | 13.43 ± 0.07 | 11.68 ± 0.04 | +15.00% |
| 1024 | 100.63 ± 0.15 | 107.44 ± 0.56 | -6.34% | 13.18 ± 0.10 | 11.42 ± 0.06 | +15.40% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
