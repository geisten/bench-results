# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m1max_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M1 Max, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M1 Max (8 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 3424.02 ± 6.10 | 1405.32 ± 3.18 | +143.65% | 122.73 ± 0.44 | 99.10 ± 0.42 | +23.85% |
| 256 | 4223.14 ± 16.60 | 1524.01 ± 1.46 | +177.11% | 121.90 ± 0.18 | 99.07 ± 0.37 | +23.05% |
| 512 | 4463.59 ± 12.00 | 1552.45 ± 2.46 | +187.52% | 120.70 ± 0.29 | 99.00 ± 0.44 | +21.92% |
| 1024 | 4559.69 ± 8.11 | 1485.65 ± 0.95 | +206.91% | 118.60 ± 0.39 | 96.27 ± 0.59 | +23.19% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
