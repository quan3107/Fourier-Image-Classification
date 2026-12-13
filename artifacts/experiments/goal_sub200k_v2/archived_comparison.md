# Archived rank-40 comparison

This comparison uses existing validation predictions for the same 4,500 images per seed, including 4,054 ordinary images. The confidence adjustment multiplies each image's class scores by a positive scalar, falling linearly from 1 at streak score 0.80 to 0.04 at 0.85 and above. A high streak score indicates that most spectral energy falls along one direction. Reducing confidence there allows the canonical five-fold temperature calibration to give ordinary predictions more confidence. The adjustment preserves every class decision.

| Seed | Model | Trainable parameters | Ordinary errors | Overall errors | Ordinary calibrated NLL | Overall calibrated NLL |
|---:|---|---:|---:|---:|---:|---:|
| 42 | W48 | 318,953 | 184 | 571 | 0.185541 | 0.456044 |
| 42 | Raw rank 40 | 195,305 | 184 | 573 | 0.188032 | 0.460619 |
| 42 | Rank 40 with confidence adjustment¹ | 195,305 | 184 | 573 | 0.166163 | 0.367285 |
| 17 | W48 | 318,953 | 203 | 600 | 0.195179 | 0.473128 |
| 17 | Raw rank 40 | 195,305 | 200 | 598 | 0.196685 | 0.474699 |
| 17 | Rank 40 with confidence adjustment¹ | 195,305 | 200 | 598 | 0.173808 | 0.374495 |
| 29 | W48 | 318,953 | 180 | 578 | 0.192405 | 0.479606 |
| 29 | Raw rank 40 | 195,305 | 179 | 579 | 0.196536 | 0.486768 |
| 29 | Rank 40 with confidence adjustment¹ | 195,305 | 179 | 579 | 0.167195 | 0.368424 |

¹ Offline calculation on archived logits. The confidence adjustment has zero fitted coefficients. The three-seed sum of ordinary errors is 563 versus 567 for W48. Overall errors sum to 1,750 versus 1,749. The adjusted ordinary and overall mean calibrated NLL values are 0.169055 and 0.370068, respectively. NLL is the average negative logarithm of the probability assigned to the correct class. Smaller values are better.

| Seed | Raw rank 40, N=1 (ms) | W48, N=1 (ms) | Raw rank 40, N=1,024 (ms) | W48, N=1,024 (ms) | McNemar p, ordinary | McNemar p, overall | Raw reload label differences |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 42 | 1.7506 | 1.6884 | 25.232 | 25.725 | 1.0000 | 0.7539 | 0/4,500 |
| 17 | 1.8547 | 1.8200 | 26.695 | 27.303 | 0.5488 | 0.8145 | 0/4,500 |
| 29 | 1.6901 | 1.6509 | 26.369 | 26.742 | 1.0000 | 1.0000 | 0/4,500 |

The earlier L4 benchmark used the same archived seed-42 W48 timing reference in each session comparison. Accuracy comparisons pair each candidate with W48 from its own seed. The latency values above cover only the earlier unadjusted, unfolded model. The prior seed-29 notebook completed its training path in 234.134 s and its load path in 7.004 s, with identical labels on all 4,500 validation images.

Across the three seeds, the paired accuracy difference was +0.0329 percentage points on ordinary images (95% bootstrap interval −0.0493 to +0.1151) and −0.0074 points overall (−0.0963 to +0.0815). The bootstrap resampled image groups together across seeds. McNemar's test compares how often each model alone gets a prediction right. These paired statistics also apply to the adjusted scores because the labels are identical.

Applying the identical adjustment to W48 gives mean calibrated NLL of 0.167295 on ordinary images and 0.368502 overall. W48 retains a small calibration advantage when both architectures use the adjustment.

The archived inputs and timing records are in the [previous experiment directory](../goal_sub200k/index.md). The [paired tests](../goal_sub200k/comparison.json), [confidence-adjusted results](archived_prediction_gate_check.json), and [reproduction script](../../../work/goal_sub200k_v2/archive_check.py) provide the numerical evidence. Experiment implementation and reporting received AI assistance.
