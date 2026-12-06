# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1616.54 ± 16.83 | 586.88 ± 3.70 | +175.45% | 52.03 ± 0.14 | 44.59 ± 0.18 | +16.69% |
| 256 | 2023.66 ± 22.15 | 619.52 ± 2.28 | +226.65% | 51.68 ± 0.10 | 44.09 ± 0.05 | +17.23% |
| 512 | 2303.02 ± 10.77 | 624.87 ± 5.73 | +268.56% | 51.62 ± 0.06 | 43.51 ± 0.09 | +18.63% |
| 1024 | 2422.52 ± 12.86 | 610.05 ± 3.87 | +297.10% | 51.35 ± 0.10 | 43.07 ± 0.13 | +19.23% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
