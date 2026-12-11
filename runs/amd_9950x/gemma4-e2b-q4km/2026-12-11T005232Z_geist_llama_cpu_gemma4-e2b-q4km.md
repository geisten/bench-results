# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `ba497de157ee`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1612.70 ± 22.36 | 589.00 ± 3.65 | +173.80% | 51.61 ± 0.19 | 44.58 ± 0.15 | +15.78% |
| 256 | 2029.44 ± 9.24 | 620.55 ± 1.11 | +227.04% | 51.50 ± 0.14 | 43.95 ± 0.11 | +17.18% |
| 512 | 2303.32 ± 5.28 | 630.05 ± 2.10 | +265.58% | 51.37 ± 0.14 | 43.43 ± 0.06 | +18.28% |
| 1024 | 2442.46 ± 3.37 | 610.25 ± 1.74 | +300.24% | 51.22 ± 0.12 | 43.07 ± 0.13 | +18.93% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
