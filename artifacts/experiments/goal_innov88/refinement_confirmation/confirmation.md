# Locked validation confirmation

**LOCKED_VALIDATION_GATE_FAILED**

All three full-data fits used the family and scripts recorded in [the lock](locked_finalist.json) with SHA-256 `c4f383307ac2186d817c31f2f444aeab4d0fc2301f69a956bf26121698fabc47`. Test membership remained sealed. All three seeds used the same pre-holdout validation benchmark previously used for the first finalist.

- Seed 17 had one singleton-versus-batch disagreement among 4,500 requests. The standalone model and direct batched inference matched every saved batched prediction.
- Seed 42 passed every confirmation gate.
- Seed 29 passed every confirmation gate.

## Accuracy and calibration

| Seed | Ordinary correct | Whole observed | Whole expected | Expected at 10% streaks | Train–val gap (pp) |
|---:|---:|---:|---:|---:|---:|
| 42 | 3,950/4,058 (97.339%) | 88.844% | 88.869% | 88.716% | 0.711 |
| 17 | 3,958/4,058 (97.536%) | 89.022% | 89.047% | 88.893% | 0.509 |
| 29 | 3,959/4,058 (97.560%) | 89.044% | 89.069% | 88.915% | 0.415 |

Whole expected accuracy assigns each high-streak row 1/9 expected correctness. The 10% projection standardizes streak prevalence.

| Seed | NLL | Empirical ECE | ECE with expected streak correctness |
|---:|---:|---:|---:|
| 42 | 0.29016 / 0.28959 | 0.00505 / 0.00491 | 0.00481 / 0.00466 |
| 17 | 0.28618 / 0.28616 | 0.00303 / 0.00471 | 0.00293 / 0.00446 |
| 29 | 0.28731 / 0.28716 | 0.00393 / 0.00390 | 0.00374 / 0.00383 |

Calibration entries give the raw value followed by the value after applying the fixed training-OOF profile.

## Deployment on the NVIDIA L4

| Seed | Student (ms) | W48 (ms) | Cropped Hartley (ms) | Largest label disagreement count |
|---:|---:|---:|---:|---:|
| 42 | 1.368 / 22.382 | 2.157 / 24.658 | 1.690 / 23.388 | 0/4,500 |
| 17 | 1.389 / 23.037 | 2.144 / 24.687 | 1.655 / 23.598 | 1/4,500 |
| 29 | 1.435 / 23.062 | 2.226 / 24.806 | 1.738 / 24.372 | 0/4,500 |

Latency entries are interleaved end-to-end medians at batch sizes 1 and 1,024. The fresh kernel blocked the original dataset, split manifest and prepared archives while testing the packaged weights and notebook.

## Paired comparisons

| Seed | Reference | Rows | Gained / lost | Change (pp) | Group bootstrap 95% (pp) | Exact McNemar p |
|---:|---|---|---:|---:|---:|---:|
| 42 | W48 | all | 144 / 75 | +1.533 | [+0.889, +2.178] | 3.631e-06 |
| 42 | W48 | ordinary | 99 / 20 | +1.947 | [+1.429, +2.489] | 9.203e-14 |
| 42 | Cropped Hartley | all | 110 / 72 | +0.844 | [+0.267, +1.422] | 0.005943 |
| 42 | Cropped Hartley | ordinary | 66 / 16 | +1.232 | [+0.813, +1.676] | 2.252e-08 |
| 17 | W48 | all | 164 / 57 | +2.378 | [+1.733, +3.022] | 3.414e-13 |
| 17 | W48 | ordinary | 128 / 20 | +2.661 | [+2.095, +3.253] | 1.804e-20 |
| 17 | Cropped Hartley | all | 107 / 74 | +0.733 | [+0.156, +1.311] | 0.01714 |
| 17 | Cropped Hartley | ordinary | 59 / 20 | +0.961 | [+0.542, +1.380] | 1.297e-05 |
| 29 | W48 | all | 147 / 64 | +1.844 | [+1.222, +2.467] | 1.078e-08 |
| 29 | W48 | ordinary | 103 / 18 | +2.095 | [+1.577, +2.637] | 1.158e-15 |
| 29 | Cropped Hartley | all | 111 / 74 | +0.822 | [+0.244, +1.422] | 0.007954 |
| 29 | Cropped Hartley | ordinary | 66 / 19 | +1.158 | [+0.715, +1.602] | 3.041e-07 |

## Model files and evidence

- Seed 42 [model](consensus128_s42.keras), [prediction notebook](consensus128_s42_predict.ipynb), [metrics](consensus128_s42_validation_metrics.json), [isolated replay](consensus128_s42_fresh_validation_full.json) and [L4 timings](consensus128_s42_timing.json).
- Seed 17 [model](consensus128_s17.keras), [prediction notebook](consensus128_s17_predict.ipynb), [metrics](consensus128_s17_validation_metrics.json), [isolated replay](consensus128_s17_fresh_validation_full.json) and [L4 timings](consensus128_s17_timing.json).
- Seed 29 [model](consensus128_s29.keras), [prediction notebook](consensus128_s29_predict.ipynb), [metrics](consensus128_s29_validation_metrics.json), [isolated replay](consensus128_s29_fresh_validation_full.json) and [L4 timings](consensus128_s29_timing.json).
