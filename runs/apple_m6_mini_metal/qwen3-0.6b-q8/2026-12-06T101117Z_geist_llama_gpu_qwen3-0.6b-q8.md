# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 7732.97 ± 31.17 | 8238.76 ± 56.97 | -6.14% | 214.03 ± 0.28 | 194.93 ± 1.14 | +9.80% |
| 256 | 10027.23 ± 52.83 | 10187.65 ± 22.05 | -1.57% | 208.57 ± 0.11 | 189.71 ± 0.66 | +9.94% |
| 512 | 9740.71 ± 39.52 | 9963.30 ± 9.66 | -2.23% | 199.90 ± 0.29 | 182.74 ± 0.37 | +9.39% |
| 1024 | 8923.42 ± 30.30 | 9272.95 ± 23.13 | -3.77% | 184.35 ± 0.26 | 170.52 ± 0.87 | +8.11% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
