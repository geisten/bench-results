# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1607.07 ± 11.21 | 589.33 ± 3.07 | +172.69% | 51.22 ± 0.16 | 44.08 ± 0.20 | +16.20% |
| 256 | 2003.40 ± 14.32 | 616.91 ± 5.57 | +224.74% | 51.00 ± 0.27 | 43.47 ± 0.21 | +17.31% |
| 512 | 2238.98 ± 25.43 | 623.89 ± 5.91 | +258.87% | 51.04 ± 0.25 | 42.92 ± 0.12 | +18.93% |
| 1024 | 2374.71 ± 31.58 | 605.60 ± 2.22 | +292.12% | 50.93 ± 0.09 | 42.66 ± 0.16 | +19.39% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
