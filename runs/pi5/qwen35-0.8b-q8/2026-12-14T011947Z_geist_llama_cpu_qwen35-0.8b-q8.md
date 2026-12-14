# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `18b2a30cc883`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 116.73 ± 0.42 | 127.60 ± 2.96 | -8.52% | 13.60 ± 0.04 | 12.19 ± 0.12 | +11.56% |
| 256 | 109.76 ± 0.22 | 103.54 ± 1.50 | +6.01% | 13.55 ± 0.08 | 12.18 ± 0.06 | +11.24% |
| 512 | 104.74 ± 0.41 | 96.38 ± 0.38 | +8.67% | 13.56 ± 0.12 | 11.55 ± 0.05 | +17.32% |
| 1024 | 100.03 ± 0.19 | 94.44 ± 0.50 | +5.92% | 13.27 ± 0.10 | 11.35 ± 0.02 | +16.96% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
