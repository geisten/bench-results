# Current GPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `nvidia_2080ti_vulkan`: 4-thread prefill, 4-thread decode, geist on `vulkan`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on NVIDIA GeForce RTX 2080 Ti, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 8621.86 ± 30.01 | 8200.34 ± 1344.74 | +5.14% | 357.04 ± 1.60 | 383.23 ± 4.17 | -6.83% |
| 256 | 11062.14 ± 1.91 | 11180.24 ± 1673.98 | -1.06% | 355.57 ± 1.78 | 383.25 ± 3.08 | -7.22% |
| 512 | 13210.86 ± 90.79 | 14190.30 ± 41.15 | -6.90% | 347.46 ± 1.82 | 373.18 ± 3.10 | -6.89% |
| 1024 | 11934.66 ± 12.60 | 13182.70 ± 32.95 | -9.47% | 328.92 ± 0.83 | 350.62 ± 4.62 | -6.19% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
