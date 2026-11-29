# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 7794.90 ± 76.94 | 8227.21 ± 40.68 | -5.25% | 214.54 ± 0.34 | 195.09 ± 0.82 | +9.97% |
| 256 | 10008.23 ± 51.06 | 10196.80 ± 51.20 | -1.85% | 209.06 ± 0.13 | 189.24 ± 1.21 | +10.47% |
| 512 | 9756.28 ± 34.27 | 9957.32 ± 11.08 | -2.02% | 200.02 ± 0.19 | 183.31 ± 0.97 | +9.12% |
| 1024 | 8917.92 ± 19.57 | 9252.27 ± 28.84 | -3.61% | 184.52 ± 0.09 | 170.40 ± 2.13 | +8.28% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
