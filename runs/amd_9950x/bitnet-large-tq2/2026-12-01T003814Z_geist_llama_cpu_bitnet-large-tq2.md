# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2556.71 ± 44.41 | 1357.74 ± 4.46 | +88.31% | 324.48 ± 1.81 | 244.57 ± 3.39 | +32.67% |
| 256 | 2478.09 ± 52.24 | 1389.72 ± 7.52 | +78.32% | 307.09 ± 5.53 | 212.80 ± 2.23 | +44.31% |
| 512 | 2330.42 ± 12.90 | 1374.28 ± 8.81 | +69.57% | 274.44 ± 3.66 | 183.28 ± 1.91 | +49.74% |
| 1024 | 2083.77 ± 18.06 | 1324.69 ± 4.64 | +57.30% | 215.27 ± 5.48 | 144.62 ± 1.06 | +48.86% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
