# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 938.57 ± 0.59 | 283.61 ± 0.04 | +230.94% | 70.41 ± 0.05 | 66.09 ± 0.14 | +6.55% |
| 256 | 1006.40 ± 0.58 | 280.17 ± 0.29 | +259.20% | 68.33 ± 0.08 | 63.48 ± 0.05 | +7.64% |
| 512 | 999.72 ± 2.65 | 275.33 ± 0.55 | +263.10% | 64.86 ± 0.12 | 62.13 ± 0.06 | +4.40% |
| 1024 | 957.65 ± 0.84 | 261.00 ± 0.61 | +266.92% | 62.41 ± 0.11 | 60.15 ± 0.09 | +3.77% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
