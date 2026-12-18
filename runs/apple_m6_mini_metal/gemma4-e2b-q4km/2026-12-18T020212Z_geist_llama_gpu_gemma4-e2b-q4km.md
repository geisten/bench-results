# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `299026f6d526`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5185.02 ± 8.72 | 2267.66 ± 2.11 | +128.65% | 88.71 ± 0.06 | 84.45 ± 0.06 | +5.04% |
| 256 | 6896.09 ± 20.90 | 2875.45 ± 2.50 | +139.83% | 88.39 ± 0.02 | 84.06 ± 0.10 | +5.15% |
| 512 | 7650.07 ± 4.00 | 2824.91 ± 1.84 | +170.81% | 87.70 ± 0.03 | 83.63 ± 0.05 | +4.86% |
| 1024 | 7925.24 ± 8.65 | 2771.07 ± 4.00 | +186.00% | 87.21 ± 0.02 | 82.74 ± 0.16 | +5.40% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
