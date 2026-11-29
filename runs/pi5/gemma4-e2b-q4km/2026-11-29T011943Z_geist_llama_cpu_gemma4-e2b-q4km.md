# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 65.80 ± 0.34 | 30.01 ± 0.09 | +119.23% | 7.67 ± 0.05 | 6.62 ± 0.01 | +15.96% |
| 256 | 70.45 ± 0.14 | 29.70 ± 0.31 | +137.23% | 7.44 ± 0.06 | 6.47 ± 0.02 | +14.91% |
| 512 | 70.36 ± 0.20 | 28.77 ± 0.17 | +144.57% | 7.24 ± 0.02 | 6.31 ± 0.04 | +14.69% |
| 1024 | 68.63 ± 0.12 | 27.92 ± 0.13 | +145.78% | 7.14 ± 0.03 | 6.26 ± 0.02 | +14.07% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
