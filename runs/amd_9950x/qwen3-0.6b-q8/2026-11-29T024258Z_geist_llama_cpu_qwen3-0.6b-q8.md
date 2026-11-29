# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2008.86 ± 113.83 | 1601.07 ± 14.41 | +25.47% | 115.60 ± 1.11 | 105.11 ± 0.94 | +9.98% |
| 256 | 2043.26 ± 65.42 | 1631.91 ± 24.94 | +25.21% | 114.49 ± 1.47 | 105.90 ± 1.47 | +8.11% |
| 512 | 1949.31 ± 27.72 | 1621.70 ± 29.64 | +20.20% | 110.39 ± 1.00 | 100.33 ± 0.60 | +10.02% |
| 1024 | 1849.23 ± 23.65 | 1521.74 ± 7.45 | +21.52% | 104.84 ± 0.31 | 91.05 ± 0.55 | +15.15% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
