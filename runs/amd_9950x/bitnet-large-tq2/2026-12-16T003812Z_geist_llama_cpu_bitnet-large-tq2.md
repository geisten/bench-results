# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2491.45 ± 109.47 | 1361.64 ± 2.47 | +82.97% | 328.02 ± 1.39 | 242.86 ± 1.78 | +35.06% |
| 256 | 2527.84 ± 25.07 | 1415.93 ± 10.87 | +78.53% | 309.83 ± 3.02 | 215.09 ± 0.71 | +44.05% |
| 512 | 2326.02 ± 19.42 | 1383.45 ± 4.00 | +68.13% | 277.63 ± 3.51 | 185.16 ± 0.88 | +49.94% |
| 1024 | 2088.87 ± 8.66 | 1334.20 ± 2.65 | +56.56% | 218.20 ± 2.02 | 145.26 ± 0.75 | +50.22% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
