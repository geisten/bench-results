# Current GPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8605.62 ± 25.83 | 8276.31 ± 1377.92 | +3.98% | 356.85 ± 1.10 | 389.64 ± 1.76 | -8.42% |
| 256 | 11024.27 ± 13.31 | 13164.65 ± 109.95 | -16.26% | 356.79 ± 0.34 | 381.84 ± 4.26 | -6.56% |
| 512 | 13257.55 ± 10.65 | 14115.70 ± 37.85 | -6.08% | 349.13 ± 0.26 | 372.66 ± 1.61 | -6.32% |
| 1024 | 11928.06 ± 6.32 | 13171.40 ± 5.85 | -9.44% | 330.52 ± 0.21 | 354.25 ± 4.01 | -6.70% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
