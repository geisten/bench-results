# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-4b-q4_0.gguf` (`298fcb5fe7a77ccc79745ae24751560c5ac56874caff4bb39b1f2055bd72b8bb`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1487.85 ± 4.78 | 1369.49 ± 2.03 | +8.64% | 50.46 ± 0.01 | 49.47 ± 0.05 | +2.00% |
| 256 | 1681.50 ± 1.79 | 1459.21 ± 1.14 | +15.23% | 50.39 ± 0.04 | 49.22 ± 0.04 | +2.37% |
| 512 | 1695.13 ± 1.75 | 1418.03 ± 3.61 | +19.54% | 50.24 ± 0.02 | 49.00 ± 0.02 | +2.53% |
| 1024 | 1692.04 ± 0.92 | 1422.41 ± 0.99 | +18.96% | 49.84 ± 0.04 | 48.76 ± 0.02 | +2.20% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
