# Current GPU head-to-head: geist vs llama.cpp

Model: `llama-3.2-3b-Q4_K_M.gguf` (`6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2612.04 ± 20.38 | 3763.86 ± 15.49 | -30.60% | 172.75 ± 1.30 | 194.04 ± 0.29 | -10.97% |
| 256 | 4081.18 ± 11.52 | 4175.02 ± 15.24 | -2.25% | 171.92 ± 0.28 | 183.74 ± 1.59 | -6.43% |
| 512 | 4905.02 ± 31.12 | 4720.93 ± 15.93 | +3.90% | 167.31 ± 0.61 | 181.41 ± 1.85 | -7.77% |
| 1024 | 4704.01 ± 5.82 | 4556.16 ± 9.32 | +3.24% | 165.42 ± 0.32 | 178.72 ± 1.39 | -7.44% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
