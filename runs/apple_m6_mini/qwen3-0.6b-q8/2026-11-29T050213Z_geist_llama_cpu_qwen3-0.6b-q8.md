# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini`: 6-thread prefill, 5-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1202.52 ± 1.42 | 1403.79 ± 3.09 | -14.34% | 181.85 ± 0.23 | 189.22 ± 0.36 | -3.90% |
| 256 | 1118.85 ± 0.66 | 1363.01 ± 0.97 | -17.91% | 166.03 ± 0.29 | 161.32 ± 0.36 | +2.92% |
| 512 | 966.42 ± 0.66 | 1254.11 ± 3.41 | -22.94% | 141.49 ± 0.24 | 142.07 ± 0.57 | -0.41% |
| 1024 | 756.80 ± 0.94 | 1065.30 ± 1.15 | -28.96% | 108.47 ± 0.23 | 106.67 ± 0.65 | +1.69% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
