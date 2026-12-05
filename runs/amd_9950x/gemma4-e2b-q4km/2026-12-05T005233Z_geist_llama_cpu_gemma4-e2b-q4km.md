# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1564.67 ± 42.99 | 577.43 ± 6.98 | +170.97% | 51.16 ± 0.37 | 44.19 ± 0.16 | +15.77% |
| 256 | 2013.81 ± 19.58 | 618.02 ± 3.78 | +225.85% | 51.36 ± 0.39 | 43.65 ± 0.07 | +17.66% |
| 512 | 2255.38 ± 20.10 | 612.04 ± 11.03 | +268.50% | 51.30 ± 0.10 | 43.30 ± 0.05 | +18.47% |
| 1024 | 2372.54 ± 32.73 | 606.22 ± 4.37 | +291.36% | 51.01 ± 0.20 | 42.94 ± 0.20 | +18.81% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
