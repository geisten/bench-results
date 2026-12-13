# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-0.8b-q8_0.gguf` (`0ad885ffd4bb022fc4f0d33a3308fa108ef8613159d3b3a67e23abca056b7a6c`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 983.90 ± 0.83 | 916.16 ± 2.51 | +7.39% | 142.97 ± 0.26 | 133.36 ± 0.47 | +7.21% |
| 256 | 978.61 ± 1.06 | 897.91 ± 5.42 | +8.99% | 141.86 ± 0.18 | 131.72 ± 0.17 | +7.70% |
| 512 | 965.45 ± 0.82 | 889.97 ± 1.59 | +8.48% | 139.64 ± 0.07 | 130.82 ± 0.22 | +6.75% |
| 1024 | 933.42 ± 0.76 | 862.55 ± 1.16 | +8.22% | 134.83 ± 0.12 | 128.48 ± 0.33 | +4.94% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
