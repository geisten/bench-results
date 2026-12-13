# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-4b-q4_0.gguf` (`298fcb5fe7a77ccc79745ae24751560c5ac56874caff4bb39b1f2055bd72b8bb`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 148.37 ± 0.09 | 169.02 ± 0.14 | -12.22% | 41.35 ± 0.07 | 41.10 ± 0.04 | +0.62% |
| 256 | 147.96 ± 0.07 | 169.77 ± 0.13 | -12.85% | 40.49 ± 0.07 | 40.43 ± 0.06 | +0.15% |
| 512 | 146.87 ± 0.02 | 168.32 ± 0.07 | -12.74% | 38.54 ± 0.03 | 39.91 ± 0.06 | -3.43% |
| 1024 | 144.66 ± 0.05 | 166.15 ± 0.08 | -12.94% | 35.00 ± 0.08 | 38.85 ± 0.04 | -9.91% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
