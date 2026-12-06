# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5153.87 ± 35.77 | 2246.00 ± 11.90 | +129.47% | 88.46 ± 0.07 | 84.39 ± 0.10 | +4.82% |
| 256 | 6844.56 ± 22.98 | 2857.93 ± 5.67 | +139.49% | 88.20 ± 0.04 | 84.09 ± 0.11 | +4.88% |
| 512 | 7609.25 ± 13.60 | 2801.55 ± 0.70 | +171.61% | 87.49 ± 0.06 | 83.51 ± 0.23 | +4.77% |
| 1024 | 7872.62 ± 11.45 | 2755.90 ± 6.12 | +185.66% | 87.00 ± 0.03 | 82.68 ± 0.18 | +5.23% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
