# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1622.49 ± 7.88 | 586.91 ± 2.03 | +176.45% | 51.65 ± 0.10 | 44.65 ± 0.07 | +15.70% |
| 256 | 2026.38 ± 11.62 | 618.77 ± 1.17 | +227.49% | 51.45 ± 0.03 | 43.93 ± 0.06 | +17.14% |
| 512 | 2303.44 ± 7.87 | 623.56 ± 3.25 | +269.40% | 51.24 ± 0.21 | 43.47 ± 0.04 | +17.87% |
| 1024 | 2425.05 ± 13.64 | 608.68 ± 2.71 | +298.41% | 51.17 ± 0.22 | 43.13 ± 0.12 | +18.66% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
