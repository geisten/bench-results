# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `18b2a30cc883`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2572.02 ± 47.88 | 1362.23 ± 1.94 | +88.81% | 324.32 ± 1.45 | 242.79 ± 3.50 | +33.58% |
| 256 | 2532.04 ± 24.86 | 1413.28 ± 7.38 | +79.16% | 309.34 ± 2.46 | 216.84 ± 0.63 | +42.66% |
| 512 | 2349.73 ± 22.43 | 1387.22 ± 5.91 | +69.38% | 276.12 ± 3.14 | 185.99 ± 0.66 | +48.46% |
| 1024 | 2085.28 ± 12.11 | 1331.62 ± 1.88 | +56.60% | 218.39 ± 4.15 | 146.38 ± 0.57 | +49.19% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
