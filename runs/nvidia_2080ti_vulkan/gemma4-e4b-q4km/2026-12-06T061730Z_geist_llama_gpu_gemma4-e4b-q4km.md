# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e4b-Q4_K_M.gguf` (`85a896a047553e842f25297ee5b031d64ff30147d9c4af17b1e4b394cd1fab87`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2456.39 ± 4.27 | 2371.00 ± 6.95 | +3.60% | 99.51 ± 0.03 | 104.24 ± 0.24 | -4.54% |
| 256 | 4043.85 ± 6.93 | 3028.40 ± 6.94 | +33.53% | 99.29 ± 0.07 | 103.50 ± 0.07 | -4.07% |
| 512 | 4760.69 ± 18.89 | 3043.63 ± 8.17 | +56.41% | 98.77 ± 0.08 | 103.05 ± 0.22 | -4.16% |
| 1024 | 4782.04 ± 4.81 | 2840.25 ± 6.35 | +68.37% | 98.51 ± 0.05 | 102.53 ± 0.25 | -3.93% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
