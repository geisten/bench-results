# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1605.72 ± 7.46 | 590.34 ± 2.33 | +172.00% | 51.83 ± 0.10 | 44.56 ± 0.15 | +16.31% |
| 256 | 2029.00 ± 10.76 | 621.67 ± 2.21 | +226.38% | 51.51 ± 0.11 | 43.97 ± 0.06 | +17.13% |
| 512 | 2291.43 ± 18.10 | 628.69 ± 2.46 | +264.48% | 51.41 ± 0.17 | 43.37 ± 0.11 | +18.56% |
| 1024 | 2427.12 ± 13.59 | 613.63 ± 2.11 | +295.53% | 51.23 ± 0.14 | 43.08 ± 0.17 | +18.91% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
