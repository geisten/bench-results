# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2529.62 ± 50.73 | 1359.24 ± 2.11 | +86.10% | 322.88 ± 2.71 | 243.78 ± 7.28 | +32.45% |
| 256 | 2493.37 ± 36.43 | 1375.88 ± 8.10 | +81.22% | 308.41 ± 3.39 | 212.35 ± 2.09 | +45.24% |
| 512 | 2318.14 ± 22.70 | 1367.21 ± 5.46 | +69.55% | 275.61 ± 3.23 | 183.88 ± 1.45 | +49.89% |
| 1024 | 2076.70 ± 12.20 | 1327.27 ± 5.98 | +56.46% | 219.06 ± 2.58 | 144.51 ± 1.44 | +51.59% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
