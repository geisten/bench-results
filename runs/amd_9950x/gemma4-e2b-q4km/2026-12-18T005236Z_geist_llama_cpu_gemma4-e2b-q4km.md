# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1605.49 ± 9.39 | 592.46 ± 2.38 | +170.99% | 51.73 ± 0.07 | 44.39 ± 0.29 | +16.54% |
| 256 | 2031.57 ± 8.72 | 622.03 ± 2.63 | +226.60% | 51.51 ± 0.05 | 43.71 ± 0.15 | +17.83% |
| 512 | 2310.51 ± 13.19 | 629.96 ± 2.27 | +266.77% | 51.42 ± 0.11 | 43.17 ± 0.18 | +19.11% |
| 1024 | 2453.26 ± 8.43 | 613.80 ± 1.09 | +299.68% | 51.38 ± 0.10 | 42.87 ± 0.19 | +19.85% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
