# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2589.45 ± 33.70 | 1360.27 ± 3.39 | +90.36% | 327.95 ± 2.88 | 238.99 ± 2.38 | +37.22% |
| 256 | 2549.01 ± 29.08 | 1398.85 ± 7.63 | +82.22% | 311.65 ± 1.51 | 211.67 ± 1.54 | +47.24% |
| 512 | 2358.33 ± 12.22 | 1373.01 ± 5.85 | +71.76% | 278.81 ± 2.00 | 184.23 ± 3.00 | +51.34% |
| 1024 | 2100.11 ± 16.20 | 1327.24 ± 2.51 | +58.23% | 222.50 ± 2.29 | 144.14 ± 1.49 | +54.37% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
