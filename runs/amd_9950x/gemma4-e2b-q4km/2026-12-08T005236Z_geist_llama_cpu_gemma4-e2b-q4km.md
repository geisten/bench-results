# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1612.91 ± 14.13 | 590.22 ± 3.42 | +173.27% | 51.78 ± 0.04 | 44.64 ± 0.08 | +15.98% |
| 256 | 2035.53 ± 10.64 | 622.76 ± 4.66 | +226.85% | 51.48 ± 0.09 | 43.84 ± 0.07 | +17.42% |
| 512 | 2308.27 ± 13.59 | 627.95 ± 4.44 | +267.59% | 51.30 ± 0.07 | 43.41 ± 0.05 | +18.18% |
| 1024 | 2432.35 ± 11.42 | 607.42 ± 2.91 | +300.44% | 51.13 ± 0.10 | 42.98 ± 0.21 | +18.96% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
