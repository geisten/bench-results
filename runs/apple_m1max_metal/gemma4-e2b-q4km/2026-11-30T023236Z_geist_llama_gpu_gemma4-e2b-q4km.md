# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m1max_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M1 Max, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M1 Max (8 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 3431.73 ± 10.72 | 1404.69 ± 1.44 | +144.30% | 122.94 ± 0.78 | 99.86 ± 0.25 | +23.11% |
| 256 | 4218.37 ± 10.41 | 1525.74 ± 1.28 | +176.48% | 122.33 ± 0.81 | 99.82 ± 0.39 | +22.55% |
| 512 | 4470.68 ± 5.65 | 1550.02 ± 1.02 | +188.43% | 121.06 ± 0.51 | 99.17 ± 0.34 | +22.07% |
| 1024 | 4557.35 ± 6.41 | 1484.68 ± 1.01 | +206.96% | 119.00 ± 0.37 | 96.49 ± 0.32 | +23.33% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
