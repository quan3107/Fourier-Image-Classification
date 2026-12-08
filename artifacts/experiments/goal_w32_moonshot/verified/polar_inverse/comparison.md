# GOAL NOT ACHIEVED

The fixed polar_inverse recipe achieved 87.6519% mean accuracy across three runs on the same 4,500 validation spectra. Ordinary and overall errors sum to 498 and 1667. The mean training–validation gap on ordinary spectra was 3.00 percentage points.

## 1. Fresh Colab L4 comparison

All methods used the same 4,054 ordinary and 446 streak validation examples. NLL is the negative log probability assigned to the true class. We report it directly from the checkpoint and after five-fold out-of-fold temperature calibration on validation, using the archived protocol. The raw checkpoint is deployable independently.

| Seed | Model | Parameters | Ordinary errors (accuracy) | All errors | Streak accuracy | Overall accuracy | Train ordinary | Gap (pp) | Ordinary NLL raw / calibrated | Overall NLL raw / calibrated | N=1 / N=1,024 (ms) |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---|---|---|
| 42 | candidate | 165,673 | 163 (95.979%) | 547 | 13.90% | 87.8444% | 98.88% | 2.90 | 0.144624 / 0.133430 | 0.348296 / 0.338315 | 1.4055 / 17.527 |
| 42 | W48 | 318,953 | 184 (95.461%) | 571 | 13.23% | 87.3111% | 99.90% | 4.44 | 0.255407 / 0.185542 | 0.490706 / 0.456045 | 1.6650 / 25.953 |
| 42 | folded | 318,473 | 184 (95.461%) | 571 | 13.23% | 87.3111% | 99.90% | 4.44 | 0.255240 / 0.185524 | 0.490611 / 0.456062 | 1.4460 / 25.608 |
| 42 | Prune48 | 192,617 | 180 (95.560%) | 567 | 13.23% | 87.4000% | 99.89% | 4.33 | 0.476941 / 0.171689 | 0.653994 / 0.410529 | 1.4533 / 24.793 |
| 17 | candidate | 165,673 | 169 (95.831%) | 551 | 14.35% | 87.7556% | 98.90% | 3.07 | 0.145811 / 0.135200 | 0.349462 / 0.340036 | 1.4490 / 18.010 |
| 17 | W48 | 318,953 | 203 (94.993%) | 600 | 10.99% | 86.6667% | 99.92% | 4.93 | 0.260155 / 0.195179 | 0.503276 / 0.473128 | 1.7420 / 26.406 |
| 17 | folded | 318,473 | 203 (94.993%) | 600 | 10.99% | 86.6667% | 99.92% | 4.93 | 0.260202 / 0.195211 | 0.503312 / 0.473153 | 1.5080 / 25.781 |
| 17 | Prune48 | 192,617 | 202 (95.017%) | 596 | 11.66% | 86.7556% | 99.90% | 4.89 | 0.483635 / 0.180597 | 0.662012 / 0.421424 | 1.5039 / 25.108 |
| 29 | candidate | 165,673 | 166 (95.905%) | 569 | 9.64% | 87.3556% | 98.93% | 3.03 | 0.141969 / 0.131045 | 0.345789 / 0.336039 | 1.4174 / 17.768 |
| 29 | W48 | 318,953 | 180 (95.560%) | 578 | 10.76% | 87.1556% | 99.88% | 4.32 | 0.252264 / 0.192404 | 0.504461 / 0.479605 | 1.7584 / 26.206 |
| 29 | folded | 318,473 | 180 (95.560%) | 578 | 10.76% | 87.1556% | 99.88% | 4.32 | 0.252289 / 0.192407 | 0.504470 / 0.479598 | 1.5176 / 25.965 |
| 29 | Prune48 | 192,617 | 177 (95.634%) | 577 | 10.31% | 87.1778% | 99.88% | 4.24 | 0.471693 / 0.174746 | 0.655073 / 0.430148 | 1.5125 / 25.247 |

For each size we warmed each model ten times and interleaved three blocks of fifty timed calls per model. Timings include input transfer, GPU execution, host transfer and string decoding. The larger request used eight batches of 128. Each seed had its own four-way comparison in the same session.

## 2. Paired uncertainty

We compared changes in correctness on the same images using exact two-sided McNemar tests and 4,000 paired bootstrap samples of image groups. Positive differences favour W32. The joint interval averages seeds within each sampled group. All comparisons use the validation set that guided development.

| Seed | Control | Subset | Fixed / lost | McNemar p | 95% difference interval (pp) |
|---:|---|---|---|---:|---|
| 42 | W48 | ordinary | 64 / 43 | 0.052668 | [+0.025, +1.036] |
| 42 | W48 | overall | 113 / 89 | 0.10537 | [-0.089, +1.156] |
| 42 | folded | ordinary | 64 / 43 | 0.052668 | [+0.025, +1.036] |
| 42 | folded | overall | 113 / 89 | 0.10537 | [-0.089, +1.156] |
| 42 | Prune48 | ordinary | 63 / 46 | 0.125 | [-0.099, +0.937] |
| 42 | Prune48 | overall | 115 / 95 | 0.18969 | [-0.178, +1.067] |
| 17 | W48 | ordinary | 76 / 42 | 0.0022427 | [+0.321, +1.381] |
| 17 | W48 | overall | 134 / 85 | 0.0011319 | [+0.444, +1.711] |
| 17 | folded | ordinary | 76 / 42 | 0.0022427 | [+0.321, +1.381] |
| 17 | folded | overall | 134 / 85 | 0.0011319 | [+0.444, +1.711] |
| 17 | Prune48 | ordinary | 77 / 44 | 0.0034509 | [+0.296, +1.357] |
| 17 | Prune48 | overall | 134 / 89 | 0.0031263 | [+0.311, +1.644] |
| 29 | W48 | ordinary | 65 / 51 | 0.22727 | [-0.173, +0.888] |
| 29 | W48 | overall | 102 / 93 | 0.56683 | [-0.400, +0.800] |
| 29 | folded | ordinary | 65 / 51 | 0.22727 | [-0.173, +0.888] |
| 29 | folded | overall | 102 / 93 | 0.56683 | [-0.400, +0.800] |
| 29 | Prune48 | ordinary | 62 / 51 | 0.34689 | [-0.247, +0.814] |
| 29 | Prune48 | overall | 99 / 91 | 0.61169 | [-0.422, +0.756] |
| All | W48 | ordinary | — | — | [+0.214, +0.954] |
| All | W48 | overall | — | — | [+0.170, +1.044] |
| All | folded | ordinary | — | — | [+0.214, +0.954] |
| All | folded | overall | — | — | [+0.170, +1.044] |
| All | Prune48 | ordinary | — | — | [+0.140, +0.888] |
| All | Prune48 | overall | — | — | [+0.104, +0.978] |

## 3. Reproducibility

| Seed | Train cells (s) | Load cells (s) | Label mismatches | Notebook | Model |
|---:|---:|---:|---:|---|---|
| 42 | 247.64 | 6.60 | 0/4,500 | [Three cells](seed_42/s1234567_project1_reduced_notebook.ipynb) | [Checkpoint](seed_42/s1234567_project1_model.keras) |
| 17 | 248.52 | 6.62 | 0/4,500 | [Three cells](seed_17/s1234567_project1_reduced_notebook.ipynb) | [Checkpoint](seed_17/s1234567_project1_model.keras) |
| 29 | 241.94 | 6.57 | 0/4,500 | [Three cells](seed_29/s1234567_project1_reduced_notebook.ipynb) | [Checkpoint](seed_29/s1234567_project1_model.keras) |

The two paths ran in separate processes. The load directory contained the checkpoint and the validation-only instructor-format stand-in, and its process guarded against opening the student dataset. The run used Python 3.13.16, Keras 3.13.2 and TensorFlow 2.21.0 with float32 and deterministic operations. The example student ID comes from the specification. Instructor performance remains unmeasured.

The grouped 95% bootstrap interval for the three-seed mean overall accuracy is 86.73% to 88.52%. It reflects resampling of validation images and does not include model-selection uncertainty.

## 4. Calibration control

Mean W32 ordinary raw and calibrated NLL were 0.144135 and 0.133225. The corresponding overall values were 0.347849 and 0.338130. Applying Softplus and cross-fitted temperature scaling to archived W48 gave 0.178338 ordinary and 0.427814 overall.
