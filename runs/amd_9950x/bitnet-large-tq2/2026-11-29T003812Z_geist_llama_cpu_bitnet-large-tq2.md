# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2520.94 ± 30.40 | 1359.56 ± 4.27 | +85.42% | 319.04 ± 3.56 | 230.92 ± 1.23 | +38.16% |
| 256 | 2465.61 ± 67.91 | 1402.20 ± 15.48 | +75.84% | 302.45 ± 3.62 | 208.61 ± 2.07 | +44.98% |
| 512 | 2336.58 ± 14.11 | 1371.32 ± 3.36 | +70.39% | 275.07 ± 4.93 | 179.51 ± 2.24 | +53.23% |
| 1024 | 2069.05 ± 28.59 | 1323.11 ± 1.59 | +56.38% | 214.97 ± 3.39 | 141.97 ± 1.09 | +51.42% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
