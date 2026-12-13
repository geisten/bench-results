# Current GPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8596.09 ± 68.96 | 8326.43 ± 1389.77 | +3.24% | 358.60 ± 2.25 | 388.36 ± 2.06 | -7.66% |
| 256 | 11063.09 ± 7.18 | 12874.00 ± 379.10 | -14.07% | 357.21 ± 0.47 | 383.17 ± 3.81 | -6.78% |
| 512 | 13270.95 ± 9.63 | 14004.35 ± 86.20 | -5.24% | 349.89 ± 0.43 | 374.74 ± 1.97 | -6.63% |
| 1024 | 11931.32 ± 10.64 | 13143.40 ± 23.85 | -9.22% | 331.26 ± 0.61 | 355.14 ± 2.28 | -6.72% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
