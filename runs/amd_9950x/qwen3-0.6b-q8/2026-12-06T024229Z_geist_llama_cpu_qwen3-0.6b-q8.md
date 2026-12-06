# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3-0.6b-q8_0.gguf` (`9465e63a22add5354d9bb4b99e90117043c7124007664907259bd16d043bb031`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 2074.00 ± 51.00 | 1610.10 ± 16.62 | +28.81% | 117.52 ± 1.28 | 106.84 ± 0.84 | +10.00% |
| 256 | 2079.87 ± 40.15 | 1668.32 ± 6.88 | +24.67% | 114.43 ± 0.35 | 107.52 ± 0.60 | +6.43% |
| 512 | 1994.20 ± 19.75 | 1666.77 ± 3.15 | +19.64% | 111.01 ± 0.42 | 102.13 ± 0.51 | +8.70% |
| 1024 | 1854.96 ± 17.29 | 1504.88 ± 32.06 | +23.26% | 105.39 ± 0.11 | 92.20 ± 0.27 | +14.31% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
