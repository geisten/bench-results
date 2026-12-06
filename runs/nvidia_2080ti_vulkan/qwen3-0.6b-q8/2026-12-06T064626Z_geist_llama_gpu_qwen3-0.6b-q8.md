# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 9586.94 ± 61.43 | 10943.97 ± 1190.34 | -12.40% | 352.02 ± 1.67 | 392.33 ± 0.84 | -10.28% |
| 256 | 14269.79 ± 6.76 | 15481.85 ± 1527.45 | -7.83% | 359.52 ± 0.15 | 351.12 ± 1.99 | +2.39% |
| 512 | 18914.97 ± 17.80 | 16810.55 ± 68.80 | +12.52% | 344.85 ± 0.28 | 340.64 ± 1.33 | +1.23% |
| 1024 | 16928.70 ± 12.44 | 15227.95 ± 24.80 | +11.17% | 335.24 ± 0.08 | 331.41 ± 4.11 | +1.16% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
