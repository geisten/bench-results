# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2559.67 ± 65.72 | 1363.30 ± 4.14 | +87.76% | 325.63 ± 1.33 | 246.32 ± 1.82 | +32.20% |
| 256 | 2551.42 ± 47.53 | 1417.11 ± 5.50 | +80.04% | 307.79 ± 1.94 | 213.57 ± 1.03 | +44.12% |
| 512 | 2360.95 ± 20.39 | 1389.19 ± 9.75 | +69.95% | 274.21 ± 1.29 | 184.40 ± 0.94 | +48.71% |
| 1024 | 2095.13 ± 7.77 | 1331.54 ± 2.85 | +57.35% | 219.52 ± 2.27 | 144.77 ± 1.69 | +51.63% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
