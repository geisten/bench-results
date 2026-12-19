# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1615.33 ± 8.27 | 589.17 ± 1.97 | +174.17% | 51.71 ± 0.02 | 44.43 ± 0.26 | +16.39% |
| 256 | 2036.33 ± 14.40 | 620.33 ± 2.86 | +228.27% | 51.28 ± 0.12 | 43.64 ± 0.23 | +17.51% |
| 512 | 2304.25 ± 18.92 | 623.79 ± 1.55 | +269.40% | 51.12 ± 0.06 | 43.40 ± 0.09 | +17.77% |
| 1024 | 2438.41 ± 10.73 | 608.06 ± 3.19 | +301.02% | 51.00 ± 0.07 | 43.09 ± 0.12 | +18.36% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
