# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e4b-Q4_K_M.gguf` (`85a896a047553e842f25297ee5b031d64ff30147d9c4af17b1e4b394cd1fab87`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 665.59 ± 7.52 | 317.86 ± 1.18 | +109.40% | 26.17 ± 0.03 | 22.84 ± 0.06 | +14.60% |
| 256 | 741.24 ± 4.68 | 323.44 ± 1.42 | +129.18% | 26.11 ± 0.02 | 22.63 ± 0.07 | +15.37% |
| 512 | 781.13 ± 5.34 | 329.39 ± 2.16 | +137.15% | 25.97 ± 0.06 | 22.46 ± 0.03 | +15.64% |
| 1024 | 795.28 ± 3.63 | 323.22 ± 1.54 | +146.05% | 25.90 ± 0.07 | 22.29 ± 0.04 | +16.20% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
