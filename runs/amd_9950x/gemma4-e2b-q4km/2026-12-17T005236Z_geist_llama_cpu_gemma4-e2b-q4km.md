# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1623.30 ± 10.61 | 588.47 ± 3.58 | +175.85% | 51.74 ± 0.15 | 44.27 ± 0.20 | +16.87% |
| 256 | 2021.69 ± 8.92 | 621.45 ± 2.60 | +225.32% | 51.39 ± 0.03 | 43.65 ± 0.20 | +17.74% |
| 512 | 2288.63 ± 10.58 | 623.80 ± 3.16 | +266.89% | 51.19 ± 0.05 | 43.24 ± 0.12 | +18.37% |
| 1024 | 2432.13 ± 9.76 | 611.12 ± 1.37 | +297.98% | 51.18 ± 0.19 | 42.99 ± 0.15 | +19.07% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
