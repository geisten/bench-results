# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.8-27b-q4_0.gguf` (`ede16c7b36e578ca87a8c70e011e4b4633a32c831c0ce76d0f474582384e671d`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 270.30 ± 0.36 | 248.15 ± 0.21 | +8.93% | 9.03 ± 0.01 | 9.16 ± 0.00 | -1.50% |
| 256 | 286.37 ± 0.21 | 256.40 ± 0.17 | +11.69% | 9.02 ± 0.00 | 9.15 ± 0.00 | -1.44% |
| 512 | 264.63 ± 0.39 | 252.44 ± 0.31 | +4.83% | 9.01 ± 0.00 | 9.14 ± 0.00 | -1.39% |
| 1024 | 264.57 ± 0.40 | 252.26 ± 0.25 | +4.88% | 8.98 ± 0.00 | 9.10 ± 0.01 | -1.36% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
