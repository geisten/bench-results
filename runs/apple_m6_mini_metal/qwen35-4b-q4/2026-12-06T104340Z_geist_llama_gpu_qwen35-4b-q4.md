# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-4b-q4_0.gguf` (`298fcb5fe7a77ccc79745ae24751560c5ac56874caff4bb39b1f2055bd72b8bb`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1491.04 ± 2.57 | 1369.59 ± 3.40 | +8.87% | 50.58 ± 0.03 | 49.63 ± 0.05 | +1.91% |
| 256 | 1681.77 ± 2.02 | 1458.96 ± 1.30 | +15.27% | 50.50 ± 0.01 | 49.42 ± 0.04 | +2.17% |
| 512 | 1696.26 ± 1.83 | 1426.47 ± 6.90 | +18.91% | 50.35 ± 0.03 | 49.15 ± 0.08 | +2.45% |
| 1024 | 1692.69 ± 1.31 | 1425.42 ± 1.56 | +18.75% | 49.92 ± 0.05 | 48.90 ± 0.04 | +2.08% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
