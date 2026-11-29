# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.8-27b-q4_0.gguf` (`ede16c7b36e578ca87a8c70e011e4b4633a32c831c0ce76d0f474582384e671d`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 95.32 ± 1.29 | 54.52 ± 0.19 | +74.85% | 4.81 ± 0.01 | 4.43 ± 0.00 | +8.75% |
| 256 | 93.87 ± 1.14 | 54.99 ± 0.25 | +70.71% | 4.82 ± 0.01 | 4.41 ± 0.00 | +9.21% |
| 512 | 94.85 ± 2.35 | 54.96 ± 0.30 | +72.57% | 4.81 ± 0.00 | 4.41 ± 0.00 | +8.98% |
| 1024 | 96.62 ± 1.29 | 54.29 ± 0.38 | +77.97% | 4.80 ± 0.01 | 4.40 ± 0.01 | +9.26% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
