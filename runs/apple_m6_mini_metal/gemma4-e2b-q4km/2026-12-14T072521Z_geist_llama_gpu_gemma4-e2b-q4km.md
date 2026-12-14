# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `18b2a30cc883`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5249.99 ± 10.03 | 2280.72 ± 3.51 | +130.19% | 90.18 ± 0.02 | 86.17 ± 0.17 | +4.65% |
| 256 | 6964.85 ± 22.15 | 2882.80 ± 4.50 | +141.60% | 89.86 ± 0.05 | 85.68 ± 0.09 | +4.88% |
| 512 | 7714.04 ± 16.71 | 2833.73 ± 2.24 | +172.22% | 89.16 ± 0.04 | 85.39 ± 0.10 | +4.41% |
| 1024 | 7991.57 ± 10.34 | 2781.75 ± 1.26 | +187.29% | 88.64 ± 0.04 | 84.53 ± 0.07 | +4.86% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
