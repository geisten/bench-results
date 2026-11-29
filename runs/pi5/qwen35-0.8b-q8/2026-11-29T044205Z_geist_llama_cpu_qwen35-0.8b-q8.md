# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 117.35 ± 0.56 | 127.26 ± 0.68 | -7.79% | 13.68 ± 0.04 | 11.98 ± 0.16 | +14.12% |
| 256 | 109.78 ± 0.34 | 103.54 ± 0.49 | +6.03% | 13.60 ± 0.07 | 12.07 ± 0.07 | +12.72% |
| 512 | 105.16 ± 0.29 | 96.20 ± 0.52 | +9.31% | 13.51 ± 0.05 | 11.53 ± 0.07 | +17.15% |
| 1024 | 100.35 ± 0.04 | 94.51 ± 0.21 | +6.18% | 13.29 ± 0.05 | 11.18 ± 0.03 | +18.85% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
