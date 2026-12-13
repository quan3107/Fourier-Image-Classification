# Locked holdout evaluation of consensus128

Across three seeds, consensus128 classified 87.7852% of the 4,500 test images correctly. Its ordinary accuracy was 96.5778%, compared with 95.3932% for Cropped Hartley and 94.1428% for archived W48. Seed 17 missed the zero-mismatch replay criterion by one prediction. Seeds 42 and 29 reproduced all 4,500.

## Test population

The manifest supplied 4,500 unique rows across 4,500 groups. 4,052 ordinary images spanned 4,052 groups. The remaining 448 images (9.9556%) met the fixed high-streak threshold of s_c ≥ 0.85 and spanned 448 groups. Both references used the same images, row order and matched training seeds. Labels stayed local until scoring.

## Accuracy

All accuracy columns are percentages. Observed uses the recorded labels. Expected assigns 1/9 expected correctness to each high-streak image at its observed prevalence. Standardized uses 90% ordinary and 10% high streak. The last column gives the largest absolute deviation of any high-streak probability from its dtype's representation of 1/9. Mean rows average seed statistics, including that maximum.

| Model | Seed | Observed | Expected | Standardized | Ordinary | High streak | Max deviation |
| --- | --- | --- | --- | --- | --- | --- | --- |
| consensus128 | 42 | 87.8444 | 88.1284 | 88.0904 | 96.6436 | 8.2589 | 0.0000000 |
| consensus128 | 17 | 87.7778 | 88.0617 | 88.0237 | 96.5696 | 8.2589 | 0.0000000 |
| consensus128 | 29 | 87.7333 | 88.0173 | 87.9793 | 96.5202 | 8.2589 | 0.0000000 |
| consensus128 | mean | 87.7852 | 88.0691 | 88.0312 | 96.5778 | 8.2589 | 0.0000000 |
| Cropped Hartley | 42 | 86.8000 | 86.8840 | 86.8466 | 95.2616 | 10.2679 | 0.3215230 |
| Cropped Hartley | 17 | 86.9333 | 87.0173 | 86.9798 | 95.4097 | 10.2679 | 0.4217990 |
| Cropped Hartley | 29 | 87.0889 | 87.1062 | 87.0687 | 95.5084 | 10.9375 | 0.5598845 |
| Cropped Hartley | mean | 86.9407 | 87.0025 | 86.9650 | 95.3932 | 10.4911 | 0.4344022 |
| W48 | 42 | 85.7556 | 85.6617 | 85.6249 | 93.9042 | 12.0536 | 0.6417992 |
| W48 | 17 | 86.0000 | 85.9506 | 85.9137 | 94.2251 | 11.6071 | 0.7547274 |
| W48 | 29 | 86.2222 | 86.0173 | 85.9803 | 94.2991 | 13.1696 | 0.8719819 |
| W48 | mean | 85.9926 | 85.8765 | 85.8396 | 94.1428 | 12.2768 | 0.7561695 |

## Probability calibration

Each cell gives empirical / expected-streak values. NLL uses natural logarithms with probabilities clipped below at 10⁻¹². Expected NLL averages all nine possible label losses on each high-streak row. ECE uses 15 equal-width confidence bins and is reported as a fraction. Each confidence is the probability of the class returned by the deployed classifier. Expected ECE replaces each high-streak correctness indicator with 1/9 before bin aggregation. Seed means average the resulting metrics.

The finalist lock fixed temperature at 1.0 and the three ordinary-image rank coefficients at -0.1015565325811483, -0.17842863987258067, -0.004072766968115714. The same locked transform was applied to ordinary probabilities from each reference for comparison. Reference raw probabilities use softmax of checkpoint logits. Each model retains its own raw high-streak probabilities. All calibration coefficients came from training data.

| Model | Seed | Raw NLL | Calibrated NLL | Raw ECE | Calibrated ECE |
| --- | --- | --- | --- | --- | --- |
| consensus128 | 42 | 0.316217 / 0.316217 | 0.313989 / 0.313989 | 0.009634 / 0.006795 | 0.007354 / 0.004515 |
| consensus128 | 17 | 0.312424 / 0.312424 | 0.311031 / 0.311031 | 0.010320 / 0.007481 | 0.007422 / 0.004583 |
| consensus128 | 29 | 0.319349 / 0.319349 | 0.316999 / 0.316999 | 0.010530 / 0.007690 | 0.007549 / 0.004709 |
| consensus128 | mean | 0.315997 / 0.315997 | 0.314006 / 0.314006 | 0.010161 / 0.007322 | 0.007442 / 0.004602 |
| Cropped Hartley | 42 | 0.354850 / 0.355024 | 0.362739 / 0.362913 | 0.008065 / 0.007275 | 0.019604 / 0.019061 |
| Cropped Hartley | 17 | 0.349751 / 0.350050 | 0.357917 / 0.358217 | 0.009069 / 0.008230 | 0.019985 / 0.019491 |
| Cropped Hartley | 29 | 0.355802 / 0.355923 | 0.364824 / 0.364944 | 0.007724 / 0.007601 | 0.021818 / 0.021892 |
| Cropped Hartley | mean | 0.353468 / 0.353666 | 0.361827 / 0.362025 | 0.008286 / 0.007702 | 0.020469 / 0.020148 |
| W48 | 42 | 0.522699 / 0.521698 | 0.615405 / 0.614405 | 0.103437 / 0.103387 | 0.152589 / 0.151503 |
| W48 | 17 | 0.523467 / 0.523938 | 0.618328 / 0.618798 | 0.103890 / 0.103420 | 0.152132 / 0.152390 |
| W48 | 29 | 0.536416 / 0.536439 | 0.627808 / 0.627832 | 0.088523 / 0.090493 | 0.140230 / 0.138181 |
| W48 | mean | 0.527527 / 0.527359 | 0.620514 / 0.620345 | 0.098617 / 0.099100 | 0.148317 / 0.147358 |

## Paired accuracy differences

Gained counts images only consensus128 classified correctly. Lost counts images only the reference classified correctly. Differences and percentile intervals are in percentage points. Each of 10,000 bootstrap draws resampled manifest groups with replacement and preserved all three seeds for each sampled image. Mean rows sum discordances over seeds and average the paired differences. Exact two-sided McNemar p-values apply to individual seed pairs. Pooling repeated predictions would count the same image three times.

| Reference | Subset | Seed | Gained | Lost | Δ (pp) | Group 95% CI (pp) | McNemar p |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Cropped Hartley | all | 42 | 110 | 63 | +1.0444 | +0.4889 to +1.6222 | 0.00043689152 |
| Cropped Hartley | all | 17 | 110 | 72 | +0.8444 | +0.2444 to +1.4222 | 0.0059425805 |
| Cropped Hartley | all | 29 | 106 | 77 | +0.6444 | +0.0667 to +1.2222 | 0.038178183 |
| Cropped Hartley | all | mean | 326 | 212 | +0.8444 | +0.3333 to +1.3481 | — |
| Cropped Hartley | ordinary | 42 | 76 | 20 | +1.3820 | +0.8885 to +1.8509 | 7.319368e-09 |
| Cropped Hartley | ordinary | 17 | 74 | 27 | +1.1599 | +0.6663 to +1.6535 | 3.1798876e-06 |
| Cropped Hartley | ordinary | 29 | 71 | 30 | +1.0118 | +0.5183 to +1.4808 | 5.5330706e-05 |
| Cropped Hartley | ordinary | mean | 221 | 77 | +1.1846 | +0.8062 to +1.5630 | — |
| W48 | all | 42 | 164 | 70 | +2.0889 | +1.4444 to +2.7556 | 7.1697741e-10 |
| W48 | all | 17 | 147 | 67 | +1.7778 | +1.1556 to +2.4222 | 4.6897017e-08 |
| W48 | all | 29 | 154 | 86 | +1.5111 | +0.8222 to +2.2000 | 1.3478026e-05 |
| W48 | all | mean | 465 | 223 | +1.7926 | +1.2370 to +2.3481 | — |
| W48 | ordinary | 42 | 136 | 25 | +2.7394 | +2.1471 to +3.3564 | 1.1168247e-19 |
| W48 | ordinary | 17 | 120 | 25 | +2.3445 | +1.7769 to +2.9368 | 4.369971e-16 |
| W48 | ordinary | 29 | 121 | 31 | +2.2211 | +1.6288 to +2.8381 | 9.2121914e-14 |
| W48 | ordinary | mean | 377 | 81 | +2.4350 | +1.9497 to +2.9204 | — |

## Ordinary errors by class

Class columns give recall (%) among ordinary rows of each true class. The last two columns count errors by direction. Pooled rows include three predictions per image.

| Model | Seed | a | b | c | d | e | f | g | h | k | f → k | k → f |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| consensus128 | 42 | 98.49 | 96.88 | 97.04 | 97.29 | 96.08 | 93.24 | 97.53 | 98.37 | 94.78 | 15 | 12 |
| consensus128 | 17 | 97.62 | 96.88 | 97.04 | 97.51 | 96.08 | 93.69 | 97.53 | 98.14 | 94.57 | 16 | 14 |
| consensus128 | 29 | 98.06 | 96.65 | 97.25 | 97.29 | 95.83 | 93.24 | 97.53 | 97.90 | 94.78 | 16 | 13 |
| consensus128 | pooled | 98.06 | 96.80 | 97.11 | 97.36 | 96.00 | 93.39 | 97.53 | 98.14 | 94.71 | 47 | 39 |
| Cropped Hartley | 42 | 97.84 | 96.65 | 96.62 | 97.06 | 94.12 | 88.96 | 96.70 | 98.14 | 91.09 | 32 | 29 |
| Cropped Hartley | 17 | 98.70 | 96.21 | 97.04 | 97.29 | 95.34 | 89.86 | 96.08 | 97.20 | 90.87 | 31 | 29 |
| Cropped Hartley | 29 | 98.06 | 96.43 | 95.98 | 97.51 | 95.83 | 89.86 | 96.70 | 96.74 | 92.39 | 27 | 21 |
| Cropped Hartley | pooled | 98.20 | 96.43 | 96.55 | 97.29 | 95.10 | 89.56 | 96.49 | 97.36 | 91.45 | 90 | 79 |
| W48 | 42 | 97.41 | 96.43 | 94.71 | 96.61 | 94.36 | 86.94 | 95.88 | 96.50 | 86.30 | 34 | 44 |
| W48 | 17 | 97.62 | 95.54 | 95.98 | 96.38 | 95.83 | 86.26 | 96.08 | 95.80 | 88.48 | 38 | 36 |
| W48 | 29 | 97.62 | 95.31 | 96.19 | 96.61 | 95.10 | 87.16 | 96.70 | 95.80 | 88.04 | 35 | 35 |
| W48 | pooled | 97.55 | 95.76 | 95.63 | 96.53 | 95.10 | 86.79 | 96.22 | 96.04 | 87.61 | 107 | 115 |

The following pairs accounted for the most two-way errors across all three seeds.

| Model | Class pairs and error counts |
| --- | --- |
| consensus128 | f ↔ k (86), f ↔ g (35), e ↔ h (19), a ↔ f (15), b ↔ h (14) |
| Cropped Hartley | f ↔ k (169), f ↔ g (46), b ↔ g (25), b ↔ h (21), e ↔ h (19) |
| W48 | f ↔ k (222), f ↔ g (50), c ↔ h (30), b ↔ h (26), b ↔ g (24) |

## Replay and provenance

The original predictions used each locked notebook’s predict_fn. The 128-row direct probability check produced the mismatch counts below. Before any labels were scored, an additional probability capture used the notebook’s native 1,024-row chunking for the reported NLL and ECE. Every accuracy and confusion count uses the deployed predict_fn decisions. A new Jupyter kernel for each seed received only the image request and the matching checkpoint. Each replay exercised the notebook and the checkpoint’s embedded inference.py on every row. The guard denied probes for the raw dataset, split manifest and label files. Comparison against the saved predictions ran outside the replay kernel.

| Seed | Trainable parameters | Rows | Direct 128 mismatches | Native 1,024 mismatches | Fresh notebook mismatches | Fresh asset mismatches |
| --- | --- | --- | --- | --- | --- | --- |
| 42 | 169846 | 4500 | 1 | 0 | 0 | 0 |
| 17 | 169846 | 4500 | 0 | 1 | 1 | 1 |
| 29 | 169846 | 4500 | 0 | 0 | 0 | 0 |

The input receipt records SHA-256 hashes for the dataset, split, lock, all nine checkpoints, three notebooks and the unlabelled request. The remote receipt records the three prediction archives and three fresh-kernel reports. [Input hashes](inputs.json) · [Remote output hashes](remote_sha256.json) · [Native probability hashes](native_sha256.json) · [Full-precision metrics and confusion matrices](holdout_summary.json)

Dataset SHA-256 `e4770a89a3208a697ba6ac392b998d409b586e688a1dda833ee8d56f1df45ded`  
Manifest SHA-256 `baad48c912822896d0ca2d8c4dc49c41087f2de8ed2e313ecfd5d89eb2c3f2ce`  
Finalist lock SHA-256 `c4f383307ac2186d817c31f2f444aeab4d0fc2301f69a956bf26121698fabc47`

At 2026-12-09T13:32:56+00:00, Colab listed p1-l4-neon-beast as active and nvidia-smi reported NVIDIA L4, 0% GPU utilization and 342 MiB allocated. The evaluation process had exited. [Session receipt](session.json)
