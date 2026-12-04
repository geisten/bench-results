# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2515.65 ± 98.26 | 1360.72 ± 2.75 | +84.88% | 325.67 ± 5.18 | 245.65 ± 6.37 | +32.57% |
| 256 | 2498.29 ± 49.66 | 1389.97 ± 13.02 | +79.74% | 307.16 ± 4.11 | 213.65 ± 1.69 | +43.76% |
| 512 | 2345.88 ± 21.51 | 1366.99 ± 5.51 | +71.61% | 274.50 ± 2.85 | 184.48 ± 1.60 | +48.80% |
| 1024 | 2066.65 ± 8.05 | 1324.61 ± 2.14 | +56.02% | 216.41 ± 3.29 | 142.48 ± 1.54 | +51.89% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
