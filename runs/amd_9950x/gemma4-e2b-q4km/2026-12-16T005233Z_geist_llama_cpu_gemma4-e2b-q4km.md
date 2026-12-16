# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1617.98 ± 12.52 | 587.22 ± 2.65 | +175.53% | 51.63 ± 0.12 | 44.57 ± 0.06 | +15.86% |
| 256 | 2038.00 ± 8.76 | 620.57 ± 2.14 | +228.41% | 51.43 ± 0.09 | 43.84 ± 0.12 | +17.31% |
| 512 | 2298.79 ± 11.34 | 626.69 ± 4.01 | +266.81% | 51.14 ± 0.09 | 43.24 ± 0.11 | +18.27% |
| 1024 | 2424.59 ± 13.82 | 610.29 ± 1.41 | +297.28% | 51.06 ± 0.11 | 43.08 ± 0.07 | +18.51% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
