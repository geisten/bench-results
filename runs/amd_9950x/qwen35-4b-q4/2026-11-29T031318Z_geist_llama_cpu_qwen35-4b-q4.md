# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-4b-q4_0.gguf` (`298fcb5fe7a77ccc79745ae24751560c5ac56874caff4bb39b1f2055bd72b8bb`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 555.18 ± 6.59 | 302.42 ± 2.81 | +83.58% | 25.99 ± 0.07 | 22.96 ± 0.03 | +13.20% |
| 256 | 544.37 ± 3.26 | 311.59 ± 1.51 | +74.71% | 26.04 ± 0.06 | 22.84 ± 0.08 | +14.03% |
| 512 | 555.34 ± 5.88 | 312.69 ± 2.38 | +77.60% | 25.97 ± 0.07 | 23.17 ± 0.17 | +12.09% |
| 1024 | 548.01 ± 6.78 | 310.44 ± 0.89 | +76.53% | 25.86 ± 0.07 | 22.96 ± 0.06 | +12.65% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
