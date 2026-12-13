# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 116.79 ± 0.51 | 129.44 ± 1.40 | -9.78% | 13.58 ± 0.11 | 11.81 ± 0.11 | +14.98% |
| 256 | 109.10 ± 0.20 | 102.84 ± 0.79 | +6.09% | 13.55 ± 0.08 | 11.95 ± 0.23 | +13.37% |
| 512 | 104.66 ± 0.26 | 95.95 ± 0.76 | +9.07% | 13.50 ± 0.04 | 11.54 ± 0.11 | +16.97% |
| 1024 | 99.60 ± 0.32 | 100.23 ± 7.04 | -0.63% | 13.22 ± 0.09 | 11.32 ± 0.07 | +16.82% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
