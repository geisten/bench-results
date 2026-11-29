# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-4b-q4_0.gguf` (`298fcb5fe7a77ccc79745ae24751560c5ac56874caff4bb39b1f2055bd72b8bb`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1988.71 ± 13.05 | 2687.22 ± 5.63 | -25.99% | 131.76 ± 0.21 | 125.35 ± 0.31 | +5.11% |
| 256 | 3001.33 ± 6.67 | 3379.12 ± 3.44 | -11.18% | 131.32 ± 0.27 | 124.25 ± 0.67 | +5.69% |
| 512 | 3504.50 ± 9.91 | 3371.32 ± 5.35 | +3.95% | 131.09 ± 0.35 | 123.95 ± 0.46 | +5.76% |
| 1024 | 3469.69 ± 1.89 | 3303.17 ± 17.42 | +5.04% | 129.66 ± 0.56 | 121.67 ± 0.90 | +6.57% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
