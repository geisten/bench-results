# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 117.66 ± 0.28 | 128.84 ± 2.81 | -8.67% | 13.75 ± 0.09 | 12.15 ± 0.23 | +13.11% |
| 256 | 110.16 ± 0.20 | 108.71 ± 6.13 | +1.34% | 13.54 ± 0.06 | 11.86 ± 0.13 | +14.15% |
| 512 | 105.40 ± 0.35 | 97.32 ± 0.77 | +8.30% | 13.53 ± 0.12 | 11.69 ± 0.11 | +15.76% |
| 1024 | 100.53 ± 0.15 | 95.01 ± 0.34 | +5.81% | 13.26 ± 0.12 | 11.43 ± 0.10 | +16.03% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
