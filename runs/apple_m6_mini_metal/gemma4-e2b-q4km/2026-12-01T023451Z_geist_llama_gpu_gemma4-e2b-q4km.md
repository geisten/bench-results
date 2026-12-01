# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5168.48 ± 40.07 | 2253.70 ± 8.59 | +129.33% | 89.18 ± 0.05 | 85.16 ± 0.04 | +4.72% |
| 256 | 6878.31 ± 29.09 | 2856.32 ± 2.98 | +140.81% | 88.92 ± 0.03 | 84.78 ± 0.08 | +4.89% |
| 512 | 7610.84 ± 11.04 | 2802.96 ± 1.88 | +171.53% | 88.19 ± 0.03 | 84.37 ± 0.06 | +4.53% |
| 1024 | 7885.08 ± 10.23 | 2752.18 ± 1.44 | +186.50% | 87.67 ± 0.03 | 83.50 ± 0.11 | +4.99% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
