# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1604.91 ± 11.85 | 572.34 ± 10.97 | +180.41% | 51.50 ± 0.40 | 44.34 ± 0.31 | +16.15% |
| 256 | 2016.19 ± 18.49 | 617.01 ± 5.25 | +226.77% | 51.50 ± 0.19 | 43.62 ± 0.20 | +18.04% |
| 512 | 2271.58 ± 20.98 | 621.35 ± 5.02 | +265.59% | 51.37 ± 0.18 | 43.17 ± 0.23 | +18.99% |
| 1024 | 2371.05 ± 26.45 | 600.14 ± 6.14 | +295.08% | 51.27 ± 0.10 | 42.93 ± 0.13 | +19.42% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
