# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 5203.37 ± 30.74 | 2269.95 ± 3.80 | +129.23% | 90.25 ± 0.06 | 86.12 ± 0.07 | +4.79% |
| 256 | 6917.98 ± 25.28 | 2864.80 ± 4.26 | +141.48% | 89.95 ± 0.06 | 85.81 ± 0.11 | +4.82% |
| 512 | 7665.65 ± 17.67 | 2808.84 ± 4.01 | +172.91% | 89.27 ± 0.03 | 85.30 ± 0.11 | +4.66% |
| 1024 | 7938.97 ± 11.20 | 2757.82 ± 1.15 | +187.87% | 88.74 ± 0.06 | 84.46 ± 0.15 | +5.07% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
