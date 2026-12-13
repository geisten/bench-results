# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e4b-Q4_K_M.gguf` (`85a896a047553e842f25297ee5b031d64ff30147d9c4af17b1e4b394cd1fab87`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2456.77 ± 3.99 | 2370.20 ± 8.23 | +3.65% | 99.55 ± 0.08 | 103.90 ± 0.12 | -4.18% |
| 256 | 4051.98 ± 5.32 | 3027.95 ± 6.81 | +33.82% | 99.17 ± 0.04 | 103.35 ± 0.14 | -4.04% |
| 512 | 4767.32 ± 9.25 | 3042.18 ± 4.13 | +56.71% | 98.67 ± 0.08 | 102.79 ± 0.21 | -4.01% |
| 1024 | 4785.36 ± 8.90 | 2848.80 ± 1.90 | +67.98% | 98.42 ± 0.02 | 102.41 ± 0.28 | -3.90% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
