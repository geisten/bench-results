# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e4b-Q4_K_M.gguf` (`85a896a047553e842f25297ee5b031d64ff30147d9c4af17b1e4b394cd1fab87`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 650.74 ± 11.33 | 314.05 ± 4.50 | +107.21% | 25.97 ± 0.03 | 22.62 ± 0.04 | +14.80% |
| 256 | 739.45 ± 10.23 | 322.39 ± 2.80 | +129.37% | 25.88 ± 0.06 | 22.47 ± 0.03 | +15.16% |
| 512 | 770.97 ± 17.52 | 327.40 ± 1.60 | +135.48% | 25.81 ± 0.03 | 22.30 ± 0.09 | +15.75% |
| 1024 | 791.10 ± 8.59 | 322.97 ± 0.80 | +144.95% | 25.74 ± 0.06 | 22.03 ± 0.04 | +16.80% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
