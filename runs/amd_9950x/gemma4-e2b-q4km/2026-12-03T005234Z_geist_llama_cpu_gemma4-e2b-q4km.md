# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `82099357204d`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1605.40 ± 13.98 | 578.15 ± 7.07 | +177.68% | 51.74 ± 0.28 | 44.16 ± 0.18 | +17.15% |
| 256 | 1946.47 ± 79.56 | 616.14 ± 5.62 | +215.91% | 51.42 ± 0.25 | 43.78 ± 0.18 | +17.43% |
| 512 | 2291.50 ± 8.35 | 621.33 ± 4.59 | +268.80% | 51.28 ± 0.25 | 43.16 ± 0.10 | +18.79% |
| 1024 | 2383.68 ± 20.54 | 606.66 ± 4.40 | +292.92% | 50.99 ± 0.09 | 42.79 ± 0.17 | +19.17% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
