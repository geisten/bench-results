# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2568.68 ± 24.51 | 1360.92 ± 2.03 | +88.75% | 327.63 ± 1.80 | 243.09 ± 3.17 | +34.78% |
| 256 | 2525.13 ± 37.67 | 1421.35 ± 6.12 | +77.66% | 309.13 ± 1.11 | 214.04 ± 1.12 | +44.42% |
| 512 | 2323.16 ± 16.53 | 1387.26 ± 6.42 | +67.46% | 275.12 ± 1.54 | 184.58 ± 1.17 | +49.05% |
| 1024 | 2089.90 ± 11.53 | 1329.81 ± 2.56 | +57.16% | 214.80 ± 2.48 | 143.60 ± 1.19 | +49.59% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
