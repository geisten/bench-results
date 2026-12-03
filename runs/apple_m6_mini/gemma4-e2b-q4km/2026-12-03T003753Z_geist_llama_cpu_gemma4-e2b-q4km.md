# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 938.75 ± 0.56 | 283.79 ± 0.12 | +230.79% | 71.84 ± 0.18 | 66.39 ± 0.09 | +8.21% |
| 256 | 1007.06 ± 0.64 | 280.33 ± 0.19 | +259.24% | 69.75 ± 0.09 | 63.79 ± 0.10 | +9.34% |
| 512 | 998.27 ± 0.60 | 275.59 ± 0.33 | +262.23% | 66.21 ± 0.05 | 62.42 ± 0.06 | +6.08% |
| 1024 | 958.80 ± 0.65 | 261.24 ± 0.79 | +267.01% | 63.65 ± 0.04 | 60.45 ± 0.10 | +5.30% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
