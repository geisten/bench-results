# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2050.72 ± 71.79 | 1618.33 ± 11.11 | +26.72% | 118.01 ± 1.15 | 107.17 ± 0.53 | +10.11% |
| 256 | 2105.13 ± 27.18 | 1672.11 ± 5.88 | +25.90% | 116.32 ± 0.76 | 107.73 ± 0.23 | +7.97% |
| 512 | 1988.76 ± 14.26 | 1665.06 ± 5.14 | +19.44% | 112.13 ± 0.47 | 102.17 ± 1.21 | +9.75% |
| 1024 | 1866.25 ± 11.70 | 1533.72 ± 5.01 | +21.68% | 105.88 ± 0.20 | 91.85 ± 0.67 | +15.28% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
