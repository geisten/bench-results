# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2560.91 ± 67.42 | 1361.31 ± 4.62 | +88.12% | 327.89 ± 2.83 | 244.63 ± 4.80 | +34.03% |
| 256 | 2552.74 ± 26.45 | 1396.74 ± 6.77 | +82.76% | 310.35 ± 2.45 | 214.48 ± 1.53 | +44.70% |
| 512 | 2354.92 ± 14.67 | 1381.68 ± 5.75 | +70.44% | 273.74 ± 4.63 | 185.32 ± 1.13 | +47.71% |
| 1024 | 2096.27 ± 23.10 | 1326.31 ± 2.46 | +58.05% | 215.67 ± 2.21 | 146.51 ± 0.78 | +47.21% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
