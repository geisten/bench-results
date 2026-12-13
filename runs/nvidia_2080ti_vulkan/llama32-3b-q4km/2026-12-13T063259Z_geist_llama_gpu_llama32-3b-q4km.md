# Current GPU head-to-head: geist vs llama.cpp

Model: `llama-3.2-3b-Q4_K_M.gguf` (`6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2613.23 ± 8.88 | 3743.17 ± 19.86 | -30.19% | 174.12 ± 0.08 | 192.90 ± 0.39 | -9.73% |
| 256 | 4083.33 ± 13.61 | 4179.99 ± 12.78 | -2.31% | 172.19 ± 0.21 | 185.68 ± 0.89 | -7.27% |
| 512 | 4932.97 ± 5.04 | 4726.35 ± 12.07 | +4.37% | 167.79 ± 0.09 | 181.59 ± 1.45 | -7.60% |
| 1024 | 4704.79 ± 3.16 | 4566.85 ± 11.81 | +3.02% | 165.57 ± 0.31 | 177.55 ± 0.39 | -6.75% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
