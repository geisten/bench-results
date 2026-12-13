# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.8-27b-q4_0.gguf` (`ede16c7b36e578ca87a8c70e011e4b4633a32c831c0ce76d0f474582384e671d`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 96.17 ± 1.70 | 55.12 ± 0.33 | +74.49% | 4.85 ± 0.00 | 4.47 ± 0.00 | +8.50% |
| 256 | 95.09 ± 0.90 | 55.64 ± 0.14 | +70.92% | 4.85 ± 0.00 | 4.47 ± 0.00 | +8.51% |
| 512 | 94.30 ± 0.68 | 54.08 ± 0.54 | +74.38% | 4.84 ± 0.00 | 4.46 ± 0.00 | +8.45% |
| 1024 | 94.83 ± 1.19 | 54.13 ± 0.40 | +75.17% | 4.84 ± 0.01 | 4.45 ± 0.00 | +8.84% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
