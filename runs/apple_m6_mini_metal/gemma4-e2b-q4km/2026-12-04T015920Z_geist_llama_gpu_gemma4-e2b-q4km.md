# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5111.03 ± 19.41 | 2246.00 ± 5.14 | +127.56% | 87.89 ± 0.01 | 83.68 ± 0.08 | +5.03% |
| 256 | 6827.03 ± 31.18 | 2854.21 ± 3.17 | +139.19% | 87.63 ± 0.03 | 83.35 ± 0.07 | +5.13% |
| 512 | 7558.65 ± 10.59 | 2801.97 ± 1.13 | +169.76% | 86.91 ± 0.03 | 82.89 ± 0.05 | +4.84% |
| 1024 | 7846.95 ± 3.79 | 2749.93 ± 3.06 | +185.35% | 86.40 ± 0.01 | 82.02 ± 0.07 | +5.34% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
