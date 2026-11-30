# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5144.28 ± 26.78 | 2249.19 ± 7.37 | +128.72% | 88.57 ± 0.05 | 84.59 ± 0.07 | +4.71% |
| 256 | 6844.84 ± 23.26 | 2856.65 ± 3.11 | +139.61% | 88.31 ± 0.06 | 84.22 ± 0.08 | +4.87% |
| 512 | 7584.57 ± 13.52 | 2803.11 ± 2.32 | +170.58% | 87.65 ± 0.02 | 83.77 ± 0.09 | +4.64% |
| 1024 | 7860.15 ± 14.43 | 2756.88 ± 2.19 | +185.11% | 87.11 ± 0.04 | 82.92 ± 0.12 | +5.04% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
