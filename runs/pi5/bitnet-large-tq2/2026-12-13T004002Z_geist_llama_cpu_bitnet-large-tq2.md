# Current CPU head-to-head: geist vs llama.cpp

Model: `bitnet_b1_58-large-TQ2_0.gguf` (`281aafb18a9f4a3124c10a1d8683e2296f0cfe8a2944da0a5667d17488a951bb`)

geist `344d1084dd8f`; llama.cpp `d81235049384`.

Host profile `pi5`: 4-thread prefill, 3-thread decode, geist on `cpu_neon`, identical counts for both engines.

4 alternating A/B cycles, 3 raw samples per cell and cycle; median ± MAD. CPU-only, same model bytes, prompt/depth shapes and thread counts. Model loading is excluded.

Host: Cortex-A76 (unavailable physical cores), Linux 6.18.33+rpt-rpi-2712.

| Seq/depth | geist pp tok/s | llama.cpp pp tok/s | geist vs llama | geist tg tok/s | llama.cpp tg tok/s | geist vs llama |
| --: | --: | --: | --: | --: | --: | --: |
| 128 | 151.30 ± 0.64 | 102.68 ± 0.25 | +47.35% | 43.72 ± 0.50 | 40.79 ± 0.11 | +7.18% |
| 256 | 144.29 ± 0.71 | 99.96 ± 0.12 | +44.35% | 39.30 ± 0.13 | 30.88 ± 0.02 | +27.26% |
| 512 | 129.11 ± 0.20 | 95.41 ± 0.15 | +35.31% | 32.45 ± 0.15 | 25.31 ± 0.08 | +28.22% |
| 1024 | 85.67 ± 0.05 | 89.30 ± 0.14 | -4.07% | 22.49 ± 0.43 | 17.91 ± 0.04 | +25.57% |

Token streams are engine-native synthetic inputs; this is compute-shape parity, not token/logit parity. Publish speedups only together with the repository's separate quality-parity gate.
