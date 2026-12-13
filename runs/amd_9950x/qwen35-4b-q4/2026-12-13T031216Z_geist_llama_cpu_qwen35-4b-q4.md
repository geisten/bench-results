# Current CPU head-to-head: geist vs llama.cpp

Model: `qwen3.5-4b-q4_0.gguf` (`298fcb5fe7a77ccc79745ae24751560c5ac56874caff4bb39b1f2055bd72b8bb`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 551.46 ± 4.01 | 306.44 ± 1.39 | +79.96% | 26.25 ± 0.06 | 23.34 ± 0.11 | +12.49% |
| 256 | 554.96 ± 3.22 | 313.63 ± 1.25 | +76.95% | 26.23 ± 0.03 | 23.40 ± 0.14 | +12.12% |
| 512 | 554.87 ± 2.50 | 314.65 ± 2.96 | +76.34% | 26.16 ± 0.06 | 23.44 ± 0.11 | +11.59% |
| 1024 | 552.38 ± 2.28 | 312.23 ± 2.15 | +76.92% | 26.04 ± 0.04 | 23.26 ± 0.05 | +11.93% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
