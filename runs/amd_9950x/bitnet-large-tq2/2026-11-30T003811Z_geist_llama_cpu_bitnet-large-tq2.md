# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2504.56 ± 88.69 | 1360.51 ± 1.47 | +84.09% | 323.42 ± 5.87 | 238.77 ± 3.55 | +35.45% |
| 256 | 2505.80 ± 24.42 | 1384.80 ± 13.37 | +80.95% | 303.18 ± 5.06 | 213.83 ± 2.31 | +41.78% |
| 512 | 2226.79 ± 115.46 | 1371.24 ± 5.62 | +62.39% | 270.67 ± 5.87 | 183.92 ± 2.54 | +47.17% |
| 1024 | 2077.21 ± 13.53 | 1325.26 ± 2.44 | +56.74% | 218.08 ± 3.85 | 141.14 ± 2.24 | +54.51% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
