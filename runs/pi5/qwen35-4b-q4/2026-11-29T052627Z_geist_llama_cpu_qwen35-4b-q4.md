# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-4b-q4_0.gguf` (`298fcb5fe7a77ccc79745ae24751560c5ac56874caff4bb39b1f2055bd72b8bb`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 17.53 ± 0.27 | 27.83 ± 0.21 | -37.00% | 4.10 ± 0.04 | 3.52 ± 0.06 | +16.68% |
| 256 | 17.24 ± 0.09 | 23.34 ± 2.39 | -26.15% | 4.10 ± 0.09 | 3.44 ± 0.02 | +19.24% |
| 512 | 16.86 ± 0.07 | 23.42 ± 0.45 | -28.04% | 4.03 ± 0.08 | 3.41 ± 0.06 | +18.07% |
| 1024 | 16.32 ± 0.02 | 23.30 ± 0.37 | -29.95% | 3.97 ± 0.09 | 3.30 ± 0.04 | +20.27% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
