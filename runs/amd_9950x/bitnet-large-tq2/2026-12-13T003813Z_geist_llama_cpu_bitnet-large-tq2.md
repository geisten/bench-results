# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2563.17 ± 38.40 | 1361.65 ± 3.51 | +88.24% | 323.71 ± 1.79 | 237.83 ± 2.07 | +36.11% |
| 256 | 2543.90 ± 24.77 | 1410.93 ± 8.94 | +80.30% | 308.01 ± 3.31 | 211.82 ± 2.56 | +45.41% |
| 512 | 2343.51 ± 25.61 | 1390.54 ± 4.34 | +68.53% | 274.52 ± 3.24 | 183.15 ± 2.25 | +49.88% |
| 1024 | 2095.25 ± 10.10 | 1329.31 ± 3.54 | +57.62% | 218.84 ± 2.39 | 143.15 ± 1.94 | +52.88% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
