# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5181.77 ± 51.39 | 2248.56 ± 6.70 | +130.45% | 89.28 ± 0.07 | 85.20 ± 0.16 | +4.78% |
| 256 | 6884.96 ± 23.31 | 2859.40 ± 2.88 | +140.78% | 88.98 ± 0.03 | 84.90 ± 0.10 | +4.81% |
| 512 | 7604.22 ± 10.16 | 2802.26 ± 2.59 | +171.36% | 88.26 ± 0.04 | 84.22 ± 0.27 | +4.80% |
| 1024 | 7875.20 ± 14.87 | 2750.35 ± 2.31 | +186.33% | 87.71 ± 0.13 | 83.33 ± 0.26 | +5.25% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
