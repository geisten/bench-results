# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2542.41 ± 72.24 | 1359.06 ± 6.39 | +87.07% | 322.25 ± 1.44 | 247.83 ± 5.51 | +30.03% |
| 256 | 2536.63 ± 31.94 | 1410.10 ± 13.58 | +79.89% | 306.68 ± 3.88 | 213.07 ± 2.19 | +43.93% |
| 512 | 2343.59 ± 16.84 | 1380.04 ± 4.83 | +69.82% | 273.59 ± 2.16 | 184.02 ± 1.19 | +48.67% |
| 1024 | 2082.62 ± 9.15 | 1329.93 ± 1.76 | +56.60% | 215.22 ± 1.40 | 143.07 ± 2.78 | +50.43% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
