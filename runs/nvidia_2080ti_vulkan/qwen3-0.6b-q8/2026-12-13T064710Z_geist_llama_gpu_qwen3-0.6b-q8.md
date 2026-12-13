# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 9592.69 ± 62.59 | 10400.10 ± 1628.74 | -7.76% | 352.25 ± 1.29 | 392.55 ± 0.78 | -10.27% |
| 256 | 14266.21 ± 13.11 | 16830.50 ± 147.25 | -15.24% | 358.43 ± 0.18 | 361.21 ± 1.49 | -0.77% |
| 512 | 18942.97 ± 9.47 | 16766.85 ± 54.35 | +12.98% | 343.63 ± 0.31 | 344.04 ± 4.02 | -0.12% |
| 1024 | 16957.29 ± 19.25 | 15206.00 ± 30.55 | +11.52% | 334.06 ± 0.25 | 338.35 ± 2.51 | -1.27% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
