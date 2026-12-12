# Current CPU head-to-head: geist vs llama.cpp

Model: `gemma4-e2b-Q4_K_M.gguf` (`740185b21d22ceb83a11c3aa62ad5842ef32c70f6096d756bbee85a1e4ec34b8`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `amd_9950x`: 16-thread prefill, 15-thread decode, geist on `cpu_x86`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: AMD Ryzen 9 9950X 16-Core Processor (16 physical cores), Linux 7.0.0-43-generic.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 1606.30 ± 8.50 | 589.95 ± 2.95 | +172.28% | 51.78 ± 0.19 | 44.81 ± 0.14 | +15.57% |
| 256 | 2020.07 ± 10.53 | 622.37 ± 3.30 | +224.58% | 51.58 ± 0.16 | 44.13 ± 0.04 | +16.88% |
| 512 | 2320.26 ± 26.61 | 630.84 ± 1.57 | +267.81% | 51.38 ± 0.06 | 43.71 ± 0.08 | +17.55% |
| 1024 | 2438.34 ± 12.20 | 613.55 ± 2.89 | +297.42% | 51.21 ± 0.11 | 43.30 ± 0.16 | +18.27% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
