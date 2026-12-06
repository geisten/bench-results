# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.8-27b-q4_0.gguf` (`ede16c7b36e578ca87a8c70e011e4b4633a32c831c0ce76d0f474582384e671d`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 99.39 ± 3.73 | 54.67 ± 0.33 | +81.81% | 4.85 ± 0.00 | 4.46 ± 0.00 | +8.70% |
| 256 | 95.89 ± 2.63 | 55.38 ± 0.22 | +73.14% | 4.84 ± 0.00 | 4.44 ± 0.01 | +9.08% |
| 512 | 95.98 ± 2.02 | 55.32 ± 0.15 | +73.51% | 4.84 ± 0.00 | 4.43 ± 0.01 | +9.25% |
| 1024 | 95.85 ± 1.16 | 54.74 ± 0.37 | +75.08% | 4.84 ± 0.00 | 4.42 ± 0.01 | +9.33% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
