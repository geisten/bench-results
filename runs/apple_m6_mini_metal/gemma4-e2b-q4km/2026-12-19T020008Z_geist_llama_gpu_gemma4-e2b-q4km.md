# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5182.61 ± 21.28 | 2269.44 ± 3.07 | +128.37% | 88.86 ± 0.03 | 84.67 ± 0.06 | +4.94% |
| 256 | 6886.26 ± 25.23 | 2878.65 ± 2.70 | +139.22% | 88.54 ± 0.06 | 84.22 ± 0.16 | +5.13% |
| 512 | 7647.16 ± 9.19 | 2822.89 ± 1.38 | +170.90% | 87.78 ± 0.06 | 83.80 ± 0.13 | +4.75% |
| 1024 | 7914.79 ± 8.60 | 2772.73 ± 1.05 | +185.45% | 87.27 ± 0.03 | 83.03 ± 0.05 | +5.11% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
