# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e4b-Q4_K_M.gguf` (`85a896a047553e842f25297ee5b031d64ff30147d9c4af17b1e4b394cd1fab87`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 670.78 ± 4.09 | 317.60 ± 2.07 | +111.20% | 26.18 ± 0.04 | 22.96 ± 0.04 | +14.01% |
| 256 | 747.43 ± 3.56 | 321.90 ± 1.59 | +132.20% | 26.06 ± 0.02 | 22.78 ± 0.06 | +14.37% |
| 512 | 789.27 ± 3.76 | 328.52 ± 2.31 | +140.25% | 26.01 ± 0.03 | 22.54 ± 0.05 | +15.37% |
| 1024 | 808.60 ± 2.49 | 322.70 ± 1.84 | +150.57% | 25.93 ± 0.06 | 22.36 ± 0.03 | +15.95% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
