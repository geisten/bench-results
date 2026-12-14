# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `18b2a30cc883`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1624.64 ± 10.22 | 591.63 ± 2.63 | +174.60% | 51.74 ± 0.17 | 45.03 ± 0.18 | +14.89% |
| 256 | 2021.89 ± 7.92 | 622.85 ± 1.81 | +224.62% | 51.47 ± 0.10 | 44.38 ± 0.08 | +15.99% |
| 512 | 2315.66 ± 15.88 | 628.90 ± 1.44 | +268.21% | 51.35 ± 0.11 | 43.86 ± 0.07 | +17.08% |
| 1024 | 2428.99 ± 5.76 | 610.59 ± 4.48 | +297.81% | 50.92 ± 0.23 | 43.58 ± 0.15 | +16.85% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
