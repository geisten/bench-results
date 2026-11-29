# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-4b-q4_0.gguf` (`298fcb5fe7a77ccc79745ae24751560c5ac56874caff4bb39b1f2055bd72b8bb`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 147.89 ± 0.49 | 169.32 ± 0.25 | -12.65% | 41.10 ± 0.06 | 40.53 ± 0.05 | +1.41% |
| 256 | 147.45 ± 0.49 | 168.93 ± 0.44 | -12.71% | 40.10 ± 0.04 | 39.80 ± 0.08 | +0.74% |
| 512 | 146.51 ± 0.32 | 167.91 ± 0.54 | -12.74% | 38.12 ± 0.13 | 39.23 ± 0.07 | -2.83% |
| 1024 | 144.19 ± 0.20 | 165.08 ± 1.15 | -12.66% | 34.42 ± 0.11 | 38.09 ± 0.07 | -9.62% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
