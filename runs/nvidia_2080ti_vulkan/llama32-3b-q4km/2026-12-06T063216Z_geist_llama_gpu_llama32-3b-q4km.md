# Current GPU head-to-head: geist vs llama.cpp

Model: `llama-3.2-3b-Q4_K_M.gguf` (`6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2610.89 ± 17.64 | 3723.95 ± 12.39 | -29.89% | 173.95 ± 0.23 | 193.22 ± 0.51 | -9.97% |
| 256 | 4079.03 ± 6.80 | 4175.51 ± 10.05 | -2.31% | 172.26 ± 0.08 | 185.70 ± 0.50 | -7.24% |
| 512 | 4920.31 ± 6.93 | 4724.02 ± 8.74 | +4.16% | 167.85 ± 0.11 | 180.83 ± 1.08 | -7.18% |
| 1024 | 4705.48 ± 8.49 | 4563.24 ± 4.81 | +3.12% | 165.58 ± 0.25 | 177.62 ± 0.40 | -6.77% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
