# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `f684c76f66b1`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5216.19 ± 16.38 | 2280.96 ± 1.96 | +128.68% | 89.52 ± 0.07 | 85.51 ± 0.08 | +4.69% |
| 256 | 6922.78 ± 35.54 | 2882.20 ± 1.72 | +140.19% | 89.26 ± 0.07 | 85.29 ± 0.14 | +4.66% |
| 512 | 7684.98 ± 7.27 | 2828.74 ± 2.50 | +171.68% | 88.56 ± 0.04 | 84.86 ± 0.06 | +4.36% |
| 1024 | 7959.12 ± 4.52 | 2778.23 ± 1.63 | +186.48% | 88.03 ± 0.07 | 84.03 ± 0.05 | +4.75% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
