# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5125.04 ± 50.77 | 2240.82 ± 5.20 | +128.71% | 87.83 ± 0.03 | 83.61 ± 0.11 | +5.05% |
| 256 | 6836.33 ± 40.68 | 2852.09 ± 4.21 | +139.70% | 87.57 ± 0.04 | 83.33 ± 0.10 | +5.09% |
| 512 | 7578.79 ± 5.77 | 2800.81 ± 4.05 | +170.59% | 86.86 ± 0.07 | 82.84 ± 0.07 | +4.86% |
| 1024 | 7847.44 ± 6.10 | 2752.55 ± 1.91 | +185.10% | 86.35 ± 0.09 | 82.03 ± 0.08 | +5.27% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
