# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 938.82 ± 0.75 | 283.86 ± 0.10 | +230.73% | 70.29 ± 0.06 | 66.37 ± 0.05 | +5.91% |
| 256 | 1006.93 ± 0.71 | 280.44 ± 0.19 | +259.05% | 68.30 ± 0.10 | 63.82 ± 0.08 | +7.02% |
| 512 | 998.07 ± 0.59 | 275.73 ± 0.42 | +261.98% | 64.85 ± 0.04 | 62.42 ± 0.05 | +3.89% |
| 1024 | 958.30 ± 0.14 | 260.97 ± 0.67 | +267.21% | 62.37 ± 0.04 | 60.46 ± 0.04 | +3.15% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
