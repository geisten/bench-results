# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1584.60 ± 36.96 | 580.42 ± 6.68 | +173.01% | 51.51 ± 0.15 | 44.41 ± 0.12 | +15.99% |
| 256 | 2029.65 ± 24.21 | 619.80 ± 4.62 | +227.47% | 51.17 ± 0.36 | 43.65 ± 0.13 | +17.22% |
| 512 | 2312.39 ± 12.38 | 622.54 ± 8.59 | +271.44% | 51.19 ± 0.31 | 43.10 ± 0.15 | +18.78% |
| 1024 | 2387.62 ± 35.26 | 607.29 ± 4.50 | +293.16% | 50.97 ± 0.15 | 42.06 ± 0.73 | +21.18% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
