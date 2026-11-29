# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 9319.30 ± 336.35 | 10115.40 ± 1582.39 | -7.87% | 350.29 ± 4.19 | 390.42 ± 3.53 | -10.28% |
| 256 | 14243.19 ± 16.24 | 14518.50 ± 2135.95 | -1.90% | 358.34 ± 2.30 | 356.42 ± 5.73 | +0.54% |
| 512 | 18905.20 ± 18.16 | 16718.95 ± 113.45 | +13.08% | 344.53 ± 0.48 | 349.65 ± 2.73 | -1.46% |
| 1024 | 16960.52 ± 11.94 | 15247.35 ± 42.20 | +11.24% | 335.26 ± 1.21 | 331.50 ± 3.98 | +1.13% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
