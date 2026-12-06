# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-4b-q4_0.gguf` (`298fcb5fe7a77ccc79745ae24751560c5ac56874caff4bb39b1f2055bd72b8bb`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 148.28 ± 0.38 | 169.41 ± 0.13 | -12.47% | 41.94 ± 0.04 | 41.94 ± 0.05 | +0.00% |
| 256 | 147.90 ± 0.12 | 169.46 ± 0.40 | -12.73% | 40.92 ± 0.10 | 41.18 ± 0.09 | -0.63% |
| 512 | 146.48 ± 0.20 | 168.07 ± 0.22 | -12.85% | 38.86 ± 0.11 | 40.58 ± 0.06 | -4.23% |
| 1024 | 144.59 ± 0.13 | 165.68 ± 0.39 | -12.73% | 35.04 ± 0.20 | 39.34 ± 0.08 | -10.92% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
