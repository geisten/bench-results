# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2557.57 ± 33.50 | 1354.64 ± 7.21 | +88.80% | 325.60 ± 0.71 | 243.84 ± 2.61 | +33.53% |
| 256 | 2536.22 ± 19.93 | 1421.12 ± 11.24 | +78.47% | 307.83 ± 5.39 | 215.17 ± 1.22 | +43.07% |
| 512 | 2351.26 ± 11.02 | 1392.76 ± 5.01 | +68.82% | 276.37 ± 2.56 | 185.13 ± 1.05 | +49.29% |
| 1024 | 2080.99 ± 14.65 | 1331.83 ± 2.33 | +56.25% | 213.70 ± 3.49 | 145.83 ± 1.42 | +46.54% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
