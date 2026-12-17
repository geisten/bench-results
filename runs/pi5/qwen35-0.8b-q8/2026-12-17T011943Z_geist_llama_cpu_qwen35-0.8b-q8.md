# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 116.90 ± 0.37 | 111.38 ± 2.84 | +4.95% | 13.35 ± 0.09 | 11.40 ± 0.22 | +17.14% |
| 256 | 108.78 ± 1.15 | 94.69 ± 18.14 | +14.89% | 13.32 ± 0.09 | 11.48 ± 0.12 | +15.98% |
| 512 | 104.62 ± 0.32 | 78.15 ± 1.50 | +33.87% | 13.25 ± 0.07 | 10.78 ± 0.10 | +22.93% |
| 1024 | 99.66 ± 0.28 | 72.92 ± 5.30 | +36.67% | 12.94 ± 0.10 | 10.59 ± 0.12 | +22.12% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
