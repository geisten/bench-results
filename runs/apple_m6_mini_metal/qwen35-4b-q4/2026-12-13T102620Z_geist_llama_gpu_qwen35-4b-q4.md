# Current GPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-4b-q4_0.gguf` (`298fcb5fe7a77ccc79745ae24751560c5ac56874caff4bb39b1f2055bd72b8bb`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `apple_m6_mini_metal`: 4-thread prefill, 4-thread decode, geist on `metal`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. Full GPU offload on Apple M6, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Apple M6 (6 physical cores), Darwin 27.2.0.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1498.86 ± 1.97 | 1375.51 ± 3.93 | +8.97% | 50.75 ± 0.03 | 49.65 ± 0.03 | +2.22% |
| 256 | 1688.09 ± 1.64 | 1469.22 ± 1.79 | +14.90% | 50.70 ± 0.04 | 49.33 ± 0.03 | +2.78% |
| 512 | 1702.46 ± 0.59 | 1421.54 ± 2.48 | +19.76% | 50.53 ± 0.03 | 49.09 ± 0.02 | +2.92% |
| 1024 | 1698.96 ± 0.41 | 1431.51 ± 2.40 | +18.68% | 50.09 ± 0.02 | 48.83 ± 0.01 | +2.59% |

Every run started on AC power with Low Power Mode off (power gate, pmset); each run's machine state records it.

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
