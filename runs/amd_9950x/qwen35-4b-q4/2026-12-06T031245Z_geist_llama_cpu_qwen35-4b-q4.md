# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-4b-q4_0.gguf` (`298fcb5fe7a77ccc79745ae24751560c5ac56874caff4bb39b1f2055bd72b8bb`)

geist `84e3468b5020`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 560.50 ± 5.74 | 305.57 ± 2.48 | +83.43% | 26.17 ± 0.09 | 23.08 ± 0.13 | +13.38% |
| 256 | 562.04 ± 4.80 | 312.56 ± 1.79 | +79.82% | 26.13 ± 0.05 | 23.09 ± 0.10 | +13.18% |
| 512 | 557.11 ± 5.59 | 313.44 ± 3.73 | +77.74% | 26.08 ± 0.03 | 23.33 ± 0.23 | +11.76% |
| 1024 | 559.02 ± 5.43 | 313.13 ± 0.94 | +78.53% | 26.00 ± 0.03 | 23.05 ± 0.28 | +12.80% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
