# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 7911.74 ± 18.05 | 8377.88 ± 12.40 | -5.56% | 217.03 ± 0.25 | 199.14 ± 0.70 | +8.98% |
| 256 | 10155.51 ± 51.28 | 10336.00 ± 10.15 | -1.75% | 211.35 ± 0.10 | 193.58 ± 0.99 | +9.18% |
| 512 | 9883.99 ± 25.22 | 10058.90 ± 8.95 | -1.74% | 202.44 ± 0.16 | 186.65 ± 0.13 | +8.46% |
| 1024 | 9042.55 ± 24.00 | 9390.01 ± 8.60 | -3.70% | 186.67 ± 0.07 | 174.07 ± 2.09 | +7.24% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
