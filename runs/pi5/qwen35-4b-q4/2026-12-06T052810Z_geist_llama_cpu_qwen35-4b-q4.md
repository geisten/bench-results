# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-4b-q4_0.gguf` (`298fcb5fe7a77ccc79745ae24751560c5ac56874caff4bb39b1f2055bd72b8bb`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 17.74 ± 0.08 | 26.71 ± 0.61 | -33.59% | 4.15 ± 0.04 | 3.51 ± 0.03 | +18.23% |
| 256 | 17.30 ± 0.08 | 23.98 ± 0.63 | -27.87% | 4.09 ± 0.04 | 3.50 ± 0.07 | +16.99% |
| 512 | 16.90 ± 0.05 | 22.96 ± 0.50 | -26.40% | 4.07 ± 0.06 | 3.43 ± 0.02 | +18.45% |
| 1024 | 16.36 ± 0.04 | 22.28 ± 0.95 | -26.58% | 3.96 ± 0.05 | 3.28 ± 0.06 | +20.85% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
