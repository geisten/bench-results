# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.8-27b-q4_0.gguf` (`ede16c7b36e578ca87a8c70e011e4b4633a32c831c0ce76d0f474582384e671d`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 268.55 ± 0.29 | 247.30 ± 0.15 | +8.59% | 8.94 ± 0.01 | 9.06 ± 0.00 | -1.33% |
| 256 | 284.45 ± 0.44 | 254.99 ± 0.21 | +11.55% | 8.93 ± 0.01 | 9.06 ± 0.00 | -1.46% |
| 512 | 262.71 ± 0.39 | 249.16 ± 0.61 | +5.44% | 8.91 ± 0.01 | 9.05 ± 0.00 | -1.47% |
| 1024 | 262.36 ± 0.40 | 248.93 ± 0.32 | +5.39% | 8.88 ± 0.01 | 9.02 ± 0.00 | -1.48% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
