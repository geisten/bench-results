# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.8-27b-q4_0.gguf` (`ede16c7b36e578ca87a8c70e011e4b4633a32c831c0ce76d0f474582384e671d`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 269.49 ± 0.30 | 247.19 ± 0.19 | +9.02% | 8.93 ± 0.02 | 9.09 ± 0.00 | -1.71% |
| 256 | 284.61 ± 0.31 | 254.66 ± 0.21 | +11.76% | 8.93 ± 0.01 | 9.08 ± 0.00 | -1.62% |
| 512 | 263.21 ± 0.26 | 249.08 ± 0.45 | +5.67% | 8.93 ± 0.01 | 9.07 ± 0.00 | -1.55% |
| 1024 | 262.46 ± 0.45 | 249.19 ± 0.53 | +5.32% | 8.89 ± 0.01 | 9.04 ± 0.00 | -1.59% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
