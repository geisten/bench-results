# Current GPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m1max_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M1 Max, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M1 Max (8 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 3429.70 ± 4.83 | 1406.76 ± 1.46 | +143.80% | 123.01 ± 0.30 | 98.94 ± 0.28 | +24.33% |
| 256 | 4244.63 ± 19.71 | 1524.43 ± 1.58 | +178.44% | 122.43 ± 0.24 | 98.92 ± 0.34 | +23.78% |
| 512 | 4477.52 ± 10.53 | 1551.43 ± 1.90 | +188.61% | 121.23 ± 0.16 | 98.81 ± 0.23 | +22.69% |
| 1024 | 4563.11 ± 5.99 | 1486.40 ± 1.27 | +206.99% | 119.52 ± 0.56 | 96.62 ± 0.42 | +23.70% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
