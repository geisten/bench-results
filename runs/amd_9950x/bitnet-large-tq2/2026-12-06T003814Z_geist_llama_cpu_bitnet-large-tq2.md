# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2499.80 ± 61.95 | 1358.74 ± 5.75 | +83.98% | 327.39 ± 3.06 | 248.78 ± 3.67 | +31.60% |
| 256 | 2551.99 ± 37.55 | 1399.99 ± 8.71 | +82.29% | 311.50 ± 2.28 | 215.05 ± 1.52 | +44.85% |
| 512 | 2355.00 ± 6.90 | 1370.74 ± 2.26 | +71.80% | 278.81 ± 3.96 | 184.81 ± 1.10 | +50.86% |
| 1024 | 2094.60 ± 12.84 | 1326.51 ± 2.57 | +57.90% | 221.85 ± 1.02 | 146.28 ± 0.67 | +51.66% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
