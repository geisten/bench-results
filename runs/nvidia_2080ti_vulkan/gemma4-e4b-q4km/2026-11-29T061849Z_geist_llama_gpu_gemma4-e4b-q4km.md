# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e4b-Q4_K_M.gguf` (`85a896a047553e842f25297ee5b031d64ff30147d9c4af17b1e4b394cd1fab87`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2454.34 ± 4.43 | 2369.15 ± 14.77 | +3.60% | 99.53 ± 0.32 | 103.72 ± 0.50 | -4.03% |
| 256 | 4044.62 ± 6.53 | 3029.14 ± 7.77 | +33.52% | 99.29 ± 0.24 | 103.17 ± 0.42 | -3.76% |
| 512 | 4747.71 ± 13.48 | 3035.98 ± 13.66 | +56.38% | 98.58 ± 0.25 | 102.66 ± 0.50 | -3.97% |
| 1024 | 4774.55 ± 11.40 | 2838.69 ± 9.99 | +68.20% | 98.03 ± 0.52 | 102.08 ± 0.38 | -3.97% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
