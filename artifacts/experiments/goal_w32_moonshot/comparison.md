# GOAL NOT ACHIEVED

The fixed polar_power recipe achieved 87.6741% mean accuracy across three runs on the same 4,500 validation spectra. Ordinary and overall errors sum to 496 and 1664. The mean training–validation gap on ordinary spectra was 2.87 percentage points.

## 1. Fresh Colab L4 comparison

All methods used the same 4,054 ordinary and 446 streak validation examples. NLL is the negative log probability assigned to the true class. We report it directly from the checkpoint and after five-fold out-of-fold temperature calibration on validation, using the archived protocol. The raw checkpoint is deployable independently.

| Seed | Model | Parameters | Ordinary errors (accuracy) | All errors | Streak accuracy | Overall accuracy | Train ordinary | Gap (pp) | Ordinary NLL raw / calibrated | Overall NLL raw / calibrated | N=1 / N=1,024 (ms) |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---|---|---|
| 42 | candidate | 165,673 | 163 (95.979%) | 549 | 13.45% | 87.8000% | 98.81% | 2.83 | 0.143681 / 0.131747 | 0.347228 / 0.336524 | 1.4768 / 18.252 |
| 42 | W48 | 318,953 | 184 (95.461%) | 571 | 13.23% | 87.3111% | 99.90% | 4.44 | 0.255407 / 0.185542 | 0.490706 / 0.456045 | 1.7804 / 26.661 |
| 42 | folded | 318,473 | 184 (95.461%) | 571 | 13.23% | 87.3111% | 99.90% | 4.44 | 0.255240 / 0.185524 | 0.490611 / 0.456062 | 1.5295 / 26.348 |
| 42 | Prune48 | 192,617 | 180 (95.560%) | 567 | 13.23% | 87.4000% | 99.89% | 4.33 | 0.476941 / 0.171689 | 0.653994 / 0.410529 | 1.5428 / 25.648 |
| 17 | candidate | 165,673 | 166 (95.905%) | 564 | 10.76% | 87.4667% | 98.70% | 2.79 | 0.141141 / 0.130161 | 0.344685 / 0.334766 | 1.4338 / 18.359 |
| 17 | W48 | 318,953 | 203 (94.993%) | 600 | 10.99% | 86.6667% | 99.92% | 4.93 | 0.260155 / 0.195179 | 0.503276 / 0.473128 | 1.7432 / 27.132 |
| 17 | folded | 318,473 | 203 (94.993%) | 600 | 10.99% | 86.6667% | 99.92% | 4.93 | 0.260202 / 0.195211 | 0.503312 / 0.473153 | 1.5033 / 26.646 |
| 17 | Prune48 | 192,617 | 202 (95.017%) | 596 | 11.66% | 86.7556% | 99.90% | 4.89 | 0.483635 / 0.180597 | 0.662012 / 0.421424 | 1.5501 / 26.302 |
| 29 | candidate | 165,673 | 167 (95.881%) | 551 | 13.90% | 87.7556% | 98.88% | 3.00 | 0.142285 / 0.131168 | 0.346002 / 0.336031 | 1.5691 / 18.183 |
| 29 | W48 | 318,953 | 180 (95.560%) | 578 | 10.76% | 87.1556% | 99.88% | 4.32 | 0.252264 / 0.192404 | 0.504461 / 0.479605 | 1.8108 / 26.828 |
| 29 | folded | 318,473 | 180 (95.560%) | 578 | 10.76% | 87.1556% | 99.88% | 4.32 | 0.252289 / 0.192407 | 0.504470 / 0.479598 | 1.6268 / 26.294 |
| 29 | Prune48 | 192,617 | 177 (95.634%) | 577 | 10.31% | 87.1778% | 99.88% | 4.24 | 0.471693 / 0.174746 | 0.655073 / 0.430148 | 1.6274 / 25.597 |

For each size we warmed each model ten times and interleaved three blocks of fifty timed calls per model. Timings include input transfer, GPU execution, host transfer and string decoding. The larger request used eight batches of 128. Each seed had its own four-way comparison in the same session.

## 2. Paired uncertainty

We compared changes in correctness on the same images using exact two-sided McNemar tests and 4,000 paired bootstrap samples of image groups. Positive differences favour W32. The joint interval averages seeds within each sampled group. All comparisons use the validation set that guided development.

| Seed | Control | Subset | Fixed / lost | McNemar p | 95% difference interval (pp) |
|---:|---|---|---|---:|---|
| 42 | W48 | ordinary | 64 / 43 | 0.052668 | [+0.000, +1.036] |
| 42 | W48 | overall | 118 / 96 | 0.15097 | [-0.133, +1.134] |
| 42 | folded | ordinary | 64 / 43 | 0.052668 | [+0.000, +1.036] |
| 42 | folded | overall | 118 / 96 | 0.15097 | [-0.133, +1.134] |
| 42 | Prune48 | ordinary | 62 / 45 | 0.12151 | [-0.075, +0.937] |
| 42 | Prune48 | overall | 116 / 98 | 0.24513 | [-0.222, +1.044] |
| 17 | W48 | ordinary | 68 / 31 | 0.00025535 | [+0.444, +1.406] |
| 17 | W48 | overall | 100 / 64 | 0.0061035 | [+0.244, +1.356] |
| 17 | folded | ordinary | 68 / 31 | 0.00025535 | [+0.444, +1.406] |
| 17 | folded | overall | 100 / 64 | 0.0061035 | [+0.244, +1.356] |
| 17 | Prune48 | ordinary | 69 / 33 | 0.0004686 | [+0.419, +1.381] |
| 17 | Prune48 | overall | 97 / 65 | 0.014612 | [+0.156, +1.267] |
| 29 | W48 | ordinary | 57 / 44 | 0.2323 | [-0.148, +0.814] |
| 29 | W48 | overall | 109 / 82 | 0.059648 | [+0.000, +1.200] |
| 29 | folded | ordinary | 57 / 44 | 0.2323 | [-0.148, +0.814] |
| 29 | folded | overall | 109 / 82 | 0.059648 | [+0.000, +1.200] |
| 29 | Prune48 | ordinary | 56 / 46 | 0.37294 | [-0.247, +0.740] |
| 29 | Prune48 | overall | 109 / 83 | 0.07092 | [-0.023, +1.178] |
| All | W48 | ordinary | — | — | [+0.247, +0.937] |
| All | W48 | overall | — | — | [+0.200, +1.059] |
| All | folded | ordinary | — | — | [+0.247, +0.937] |
| All | folded | overall | — | — | [+0.200, +1.059] |
| All | Prune48 | ordinary | — | — | [+0.173, +0.863] |
| All | Prune48 | overall | — | — | [+0.126, +0.993] |

## 3. Reproducibility

| Seed | Train cells (s) | Load cells (s) | Label mismatches | Notebook | Model |
|---:|---:|---:|---:|---|---|
| 42 | 222.22 | 7.26 | 0/4,500 | [Three cells](seed_42/s1234567_project1_reduced_notebook.ipynb) | [Checkpoint](seed_42/s1234567_project1_model.keras) |
| 17 | 216.80 | 6.84 | 0/4,500 | [Three cells](seed_17/s1234567_project1_reduced_notebook.ipynb) | [Checkpoint](seed_17/s1234567_project1_model.keras) |
| 29 | 216.58 | 6.76 | 0/4,500 | [Three cells](seed_29/s1234567_project1_reduced_notebook.ipynb) | [Checkpoint](seed_29/s1234567_project1_model.keras) |

The two paths ran in separate processes. The load directory contained the checkpoint and the validation-only instructor-format stand-in, and its process guarded against opening the student dataset. The run used Python 3.13.16, Keras 3.13.2 and TensorFlow 2.21.0 with float32 and deterministic operations. The example student ID comes from the specification. Instructor performance remains unmeasured.

The grouped 95% bootstrap interval for the three-seed mean overall accuracy is 86.74% to 88.56%. It reflects resampling of validation images and does not include model-selection uncertainty.

## 4. Calibration control

Mean W32 ordinary raw and calibrated NLL were 0.142369 and 0.131025. The corresponding overall values were 0.345972 and 0.335774. Applying Softplus and cross-fitted temperature scaling to archived W48 gave 0.178338 ordinary and 0.427814 overall.
