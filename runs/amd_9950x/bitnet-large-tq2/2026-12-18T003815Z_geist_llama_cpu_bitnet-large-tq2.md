# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2544.96 ± 39.75 | 1361.87 ± 3.09 | +86.87% | 324.35 ± 4.49 | 242.72 ± 3.96 | +33.63% |
| 256 | 2528.96 ± 16.50 | 1413.84 ± 12.58 | +78.87% | 305.67 ± 2.46 | 215.50 ± 1.33 | +41.84% |
| 512 | 2333.12 ± 18.24 | 1381.58 ± 2.31 | +68.87% | 273.69 ± 2.40 | 185.46 ± 1.06 | +47.57% |
| 1024 | 2087.42 ± 11.35 | 1331.61 ± 1.79 | +56.76% | 211.17 ± 3.33 | 143.42 ± 1.73 | +47.24% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
