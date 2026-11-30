# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1601.09 ± 32.93 | 588.04 ± 5.37 | +172.28% | 51.54 ± 0.32 | 44.20 ± 0.32 | +16.61% |
| 256 | 1995.43 ± 29.81 | 614.50 ± 5.69 | +224.72% | 51.43 ± 0.37 | 43.74 ± 0.13 | +17.59% |
| 512 | 2261.09 ± 44.51 | 617.93 ± 7.50 | +265.92% | 51.05 ± 0.42 | 43.17 ± 0.17 | +18.25% |
| 1024 | 2419.98 ± 18.21 | 606.59 ± 3.84 | +298.95% | 50.95 ± 0.18 | 42.43 ± 0.52 | +20.06% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
