# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `ba497de157ee`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2556.53 ± 51.84 | 1360.96 ± 3.16 | +87.85% | 321.83 ± 6.33 | 242.74 ± 1.63 | +32.58% |
| 256 | 2562.31 ± 31.82 | 1412.62 ± 5.41 | +81.39% | 309.18 ± 2.99 | 213.92 ± 1.55 | +44.53% |
| 512 | 2355.85 ± 30.98 | 1384.08 ± 5.40 | +70.21% | 273.24 ± 4.65 | 184.16 ± 3.05 | +48.38% |
| 1024 | 2093.99 ± 19.09 | 1330.53 ± 2.48 | +57.38% | 216.76 ± 1.67 | 145.27 ± 0.91 | +49.21% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
