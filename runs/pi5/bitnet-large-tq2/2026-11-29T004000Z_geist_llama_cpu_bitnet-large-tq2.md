# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `818f2c0509b2`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 153.12 ± 0.22 | 103.41 ± 0.15 | +48.07% | 44.72 ± 0.26 | 41.22 ± 0.14 | +8.50% |
| 256 | 146.12 ± 0.45 | 100.38 ± 0.17 | +45.57% | 39.90 ± 0.27 | 31.17 ± 0.08 | +27.99% |
| 512 | 129.98 ± 0.32 | 96.13 ± 0.20 | +35.21% | 32.61 ± 0.31 | 25.52 ± 0.03 | +27.80% |
| 1024 | 86.38 ± 0.07 | 89.95 ± 0.10 | -3.97% | 22.67 ± 0.73 | 18.05 ± 0.05 | +25.61% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
