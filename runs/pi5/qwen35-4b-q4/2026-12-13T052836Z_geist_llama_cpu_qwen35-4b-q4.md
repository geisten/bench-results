# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-4b-q4_0.gguf` (`298fcb5fe7a77ccc79745ae24751560c5ac56874caff4bb39b1f2055bd72b8bb`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 17.66 ± 0.09 | 27.22 ± 0.55 | -35.12% | 4.08 ± 0.04 | 3.50 ± 0.04 | +16.42% |
| 256 | 17.20 ± 0.05 | 22.33 ± 1.46 | -22.95% | 4.03 ± 0.03 | 3.42 ± 0.01 | +17.77% |
| 512 | 16.80 ± 0.04 | 23.61 ± 0.58 | -28.83% | 4.01 ± 0.02 | 3.42 ± 0.05 | +17.27% |
| 1024 | 16.30 ± 0.05 | 21.93 ± 0.80 | -25.67% | 3.91 ± 0.02 | 3.31 ± 0.03 | +18.19% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
