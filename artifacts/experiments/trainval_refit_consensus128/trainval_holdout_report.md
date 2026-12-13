# Consensus128 train-plus-validation refit

The three refits averaged 87.7630% observed accuracy and 96.5531% ordinary accuracy. All 4,500 locked test rows had previously been evaluated using the train-only checkpoints.

The refit used 21,000 training and 4,500 validation images, with zero test row or group overlap. Source verification passed on 22,843 of 22,978 ordinary fit rows. Each seed retrained all precursor stages. The only edit to the original teacher code bound its data check to the refit bundle SHA-256 `72d267c555714678ad48ccb0e8618daffffd65cc3dda730caf2f3fde5820f822`. Seed 42 was downloaded and verified before seed 17 started. Seeds 42 and 17 used fresh processes for individual stages. Seed 29 used one Python process for all ten training stages, with immutable cached fit arrays, float32 policy checks, Keras session clearing and garbage collection between stages. [Seed 29 execution receipt](shared_stages_s29.json)

## Test accuracy

All accuracy columns are percentages. The test included 4,052 ordinary rows and 448 high streaks (9.9556%) in 4,500 groups. Expected accuracy gives high streaks 1/9 correctness. The standardized column sets streak prevalence to 10%. The deviation column is the maximum absolute high-streak probability difference from representable 1/9, averaged across seeds in mean rows.

| Model | Seed | Observed | Expected | Standardized | Ordinary | High streak | Max deviation |
| --- | --- | --- | --- | --- | --- | --- | --- |
| consensus128 train + val | 42 | 87.8000 | 88.0840 | 88.0460 | 96.5943 | 8.2589 | 0.0000000 |
| consensus128 train + val | 17 | 87.7111 | 87.9951 | 87.9571 | 96.4956 | 8.2589 | 0.0000000 |
| consensus128 train + val | 29 | 87.7778 | 88.0617 | 88.0237 | 96.5696 | 8.2589 | 0.0000000 |
| consensus128 train + val | mean | 87.7630 | 88.0469 | 88.0089 | 96.5531 | 8.2589 | 0.0000000 |
| consensus128 train only | 42 | 87.8444 | 88.1284 | 88.0904 | 96.6436 | 8.2589 | 0.0000000 |
| consensus128 train only | 17 | 87.7778 | 88.0617 | 88.0237 | 96.5696 | 8.2589 | 0.0000000 |
| consensus128 train only | 29 | 87.7333 | 88.0173 | 87.9793 | 96.5202 | 8.2589 | 0.0000000 |
| consensus128 train only | mean | 87.7852 | 88.0691 | 88.0312 | 96.5778 | 8.2589 | 0.0000000 |
| Cropped Hartley | 42 | 86.8000 | 86.8840 | 86.8466 | 95.2616 | 10.2679 | 0.3215230 |
| Cropped Hartley | 17 | 86.9333 | 87.0173 | 86.9798 | 95.4097 | 10.2679 | 0.4217990 |
| Cropped Hartley | 29 | 87.0889 | 87.1062 | 87.0687 | 95.5084 | 10.9375 | 0.5598845 |
| Cropped Hartley | mean | 86.9407 | 87.0025 | 86.9650 | 95.3932 | 10.4911 | 0.4344022 |
| W48 | 42 | 85.7556 | 85.6617 | 85.6249 | 93.9042 | 12.0536 | 0.6417992 |
| W48 | 17 | 86.0000 | 85.9506 | 85.9137 | 94.2251 | 11.6071 | 0.7547274 |
| W48 | 29 | 86.2222 | 86.0173 | 85.9803 | 94.2991 | 13.1696 | 0.8719819 |
| W48 | mean | 85.9926 | 85.8765 | 85.8396 | 94.1428 | 12.2768 | 0.7561695 |

## Frozen calibration

Cells show empirical / expected-streak results. The same ordinary-only rank profile from training OOF was used for every family. NLL uses natural logarithms. ECE uses 15 equal-width confidence bins. All accuracy decisions came from the original deployed predictions.

| Model | Seed | Raw NLL | Calibrated NLL | Raw ECE | Calibrated ECE |
| --- | --- | --- | --- | --- | --- |
| consensus128 train + val | 42 | 0.314432 / 0.314432 | 0.312138 / 0.312138 | 0.009635 / 0.007312 | 0.009051 / 0.006433 |
| consensus128 train + val | 17 | 0.314839 / 0.314839 | 0.312388 / 0.312388 | 0.010086 / 0.007246 | 0.006539 / 0.003700 |
| consensus128 train + val | 29 | 0.314664 / 0.314664 | 0.312038 / 0.312038 | 0.009652 / 0.006999 | 0.007527 / 0.004687 |
| consensus128 train + val | mean | 0.314645 / 0.314645 | 0.312188 / 0.312188 | 0.009791 / 0.007186 | 0.007706 / 0.004940 |
| consensus128 train only | 42 | 0.316217 / 0.316217 | 0.313989 / 0.313989 | 0.009634 / 0.006795 | 0.007354 / 0.004515 |
| consensus128 train only | 17 | 0.312424 / 0.312424 | 0.311031 / 0.311031 | 0.010320 / 0.007481 | 0.007422 / 0.004583 |
| consensus128 train only | 29 | 0.319349 / 0.319349 | 0.316999 / 0.316999 | 0.010530 / 0.007690 | 0.007549 / 0.004709 |
| consensus128 train only | mean | 0.315997 / 0.315997 | 0.314006 / 0.314006 | 0.010161 / 0.007322 | 0.007442 / 0.004602 |
| Cropped Hartley | 42 | 0.354850 / 0.355024 | 0.362739 / 0.362913 | 0.008065 / 0.007275 | 0.019604 / 0.019061 |
| Cropped Hartley | 17 | 0.349751 / 0.350050 | 0.357917 / 0.358217 | 0.009069 / 0.008230 | 0.019985 / 0.019491 |
| Cropped Hartley | 29 | 0.355802 / 0.355923 | 0.364824 / 0.364944 | 0.007724 / 0.007601 | 0.021818 / 0.021892 |
| Cropped Hartley | mean | 0.353468 / 0.353666 | 0.361827 / 0.362025 | 0.008286 / 0.007702 | 0.020469 / 0.020148 |
| W48 | 42 | 0.522699 / 0.521698 | 0.615405 / 0.614405 | 0.103437 / 0.103387 | 0.152589 / 0.151503 |
| W48 | 17 | 0.523467 / 0.523938 | 0.618328 / 0.618798 | 0.103890 / 0.103420 | 0.152132 / 0.152390 |
| W48 | 29 | 0.536416 / 0.536439 | 0.627808 / 0.627832 | 0.088523 / 0.090493 | 0.140230 / 0.138181 |
| W48 | mean | 0.527527 / 0.527359 | 0.620514 / 0.620345 | 0.098617 / 0.099100 | 0.148317 / 0.147358 |

## Paired differences

The refit is the candidate in every comparison. Intervals are 95% percentiles of 10,000 paired group resamples with all seeds on each row kept together. Mean-row discordances are sums across seeds. Exact two-sided McNemar p-values are per seed.

| Reference | Subset | Seed | Gained | Lost | Delta (pp) | 95% CI (pp) | Exact p |
| --- | --- | --- | --- | --- | --- | --- | --- |
| consensus128 train only | all | 42 | 21 | 23 | -0.0444 | -0.3333 to +0.2444 | 0.88039582 |
| consensus128 train only | all | 17 | 18 | 21 | -0.0667 | -0.3333 to +0.2000 | 0.74925862 |
| consensus128 train only | all | 29 | 19 | 17 | +0.0444 | -0.2222 to +0.3111 | 0.8679394 |
| consensus128 train only | all | mean | 58 | 61 | -0.0222 | -0.1926 to +0.1407 | — |
| consensus128 train only | ordinary | 42 | 21 | 23 | -0.0494 | -0.3702 to +0.2715 | 0.88039582 |
| consensus128 train only | ordinary | 17 | 18 | 21 | -0.0740 | -0.3702 to +0.2468 | 0.74925862 |
| consensus128 train only | ordinary | 29 | 19 | 17 | +0.0494 | -0.2468 to +0.3455 | 0.8679394 |
| consensus128 train only | ordinary | mean | 58 | 61 | -0.0247 | -0.2057 to +0.1645 | — |
| Cropped Hartley | all | 42 | 110 | 65 | +1.0000 | +0.4444 to +1.5778 | 0.00083057916 |
| Cropped Hartley | all | 17 | 108 | 73 | +0.7778 | +0.2000 to +1.3556 | 0.011291549 |
| Cropped Hartley | all | 29 | 103 | 72 | +0.6889 | +0.1328 to +1.2667 | 0.023068185 |
| Cropped Hartley | all | mean | 321 | 210 | +0.8222 | +0.3259 to +1.3259 | — |
| Cropped Hartley | ordinary | 42 | 76 | 22 | +1.3327 | +0.8638 to +1.8016 | 3.8964132e-08 |
| Cropped Hartley | ordinary | 17 | 72 | 28 | +1.0859 | +0.6170 to +1.5795 | 1.257915e-05 |
| Cropped Hartley | ordinary | 29 | 68 | 25 | +1.0612 | +0.5923 to +1.5301 | 9.3756353e-06 |
| Cropped Hartley | ordinary | mean | 216 | 75 | +1.1599 | +0.7815 to +1.5301 | — |
| W48 | all | 42 | 164 | 72 | +2.0444 | +1.3778 to +2.7111 | 1.9848161e-09 |
| W48 | all | 17 | 145 | 68 | +1.7111 | +1.0889 to +2.3556 | 1.4152056e-07 |
| W48 | all | 29 | 154 | 84 | +1.5556 | +0.8883 to +2.2444 | 6.6902783e-06 |
| W48 | all | mean | 463 | 224 | +1.7704 | +1.2296 to +2.3259 | — |
| W48 | ordinary | 42 | 136 | 27 | +2.6900 | +2.0731 to +3.3070 | 1.0690202e-18 |
| W48 | ordinary | 17 | 118 | 26 | +2.2705 | +1.7029 to +2.8628 | 3.3595939e-15 |
| W48 | ordinary | 29 | 121 | 29 | +2.2705 | +1.7022 to +2.8628 | 1.4617212e-14 |
| W48 | ordinary | mean | 375 | 82 | +2.4103 | +1.9250 to +2.8957 | — |

## Ordinary f and k

| Model | Seed | f recall (%) | k recall (%) | f → k | k → f |
| --- | --- | --- | --- | --- | --- |
| consensus128 train + val | 42 | 94.369 | 94.565 | 15 | 14 |
| consensus128 train + val | 17 | 93.919 | 94.130 | 15 | 14 |
| consensus128 train + val | 29 | 93.018 | 95.000 | 18 | 12 |
| consensus128 train + val | pooled | 93.769 | 94.565 | 48 | 40 |
| consensus128 train only | 42 | 93.243 | 94.783 | 15 | 12 |
| consensus128 train only | 17 | 93.694 | 94.565 | 16 | 14 |
| consensus128 train only | 29 | 93.243 | 94.783 | 16 | 13 |
| consensus128 train only | pooled | 93.393 | 94.710 | 47 | 39 |
| Cropped Hartley | 42 | 88.964 | 91.087 | 32 | 29 |
| Cropped Hartley | 17 | 89.865 | 90.870 | 31 | 29 |
| Cropped Hartley | 29 | 89.865 | 92.391 | 27 | 21 |
| Cropped Hartley | pooled | 89.565 | 91.449 | 90 | 79 |
| W48 | 42 | 86.937 | 86.304 | 34 | 44 |
| W48 | 17 | 86.261 | 88.478 | 38 | 36 |
| W48 | 29 | 87.162 | 88.043 | 35 | 35 |
| W48 | pooled | 86.787 | 87.609 | 107 | 115 |

## All ordinary classes

Recall (%) pools the three seed predictions for each class. The second table counts confusions in both directions across seeds, so a test image can contribute up to three errors.

| Model | a | b | c | d | e | f | g | h | k |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| consensus128 train + val | 97.77 | 96.88 | 97.25 | 97.59 | 96.00 | 93.77 | 96.91 | 98.21 | 94.57 |
| consensus128 train only | 98.06 | 96.80 | 97.11 | 97.36 | 96.00 | 93.39 | 97.53 | 98.14 | 94.71 |
| Cropped Hartley | 98.20 | 96.43 | 96.55 | 97.29 | 95.10 | 89.56 | 96.49 | 97.36 | 91.45 |
| W48 | 97.55 | 95.76 | 95.63 | 96.53 | 95.10 | 86.79 | 96.22 | 96.04 | 87.61 |

| Model | Most frequent | Second | Third | Fourth | Fifth |
| --- | --- | --- | --- | --- | --- |
| consensus128 train + val | 88 (fk) | 38 (fg) | 17 (eh) | 16 (ce) | 15 (dk) |
| consensus128 train only | 86 (fk) | 35 (fg) | 19 (eh) | 15 (af) | 14 (bh) |
| Cropped Hartley | 169 (fk) | 46 (fg) | 25 (bg) | 21 (bh) | 19 (eh) |
| W48 | 222 (fk) | 50 (fg) | 30 (ch) | 26 (bh) | 24 (bg) |

## Same-session L4 timing

Median elapsed milliseconds over 45 interleaved calls per model and request size, after three warm-ups. Predictions synchronized to the host.

| Seed | Model | N = 1 (ms) | N = 1,024 (ms) |
| --- | --- | --- | --- |
| 42 | refit | 1.5348 | 23.2229 |
| 42 | W48 | 2.1885 | 25.1052 |
| 42 | Cropped_Hartley | 1.7793 | 25.1145 |
| 17 | refit | 1.4838 | 23.2229 |
| 17 | W48 | 2.2276 | 24.6170 |
| 17 | Cropped_Hartley | 1.8074 | 24.0053 |
| 29 | refit | 1.4364 | 20.4837 |
| 29 | W48 | 2.2109 | 24.7046 |
| 29 | Cropped_Hartley | 1.7276 | 25.3810 |

## Deployment verification

The replay kernel received the unlabelled test request and its checkpoint. The table counts disagreements with the original batched notebook on 4,500 rows. The last column counts high-streak rows with any nonuniform probability.

| Seed | Parameters | Notebook batch | Notebook single | Asset batch | Asset single | Probability argmax | Nonuniform streak |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 42 | 169846 | 0 | 1 | 0 | 1 | 0 | 0 |
| 17 | 169846 | 0 | 0 | 0 | 0 | 0 | 0 |
| 29 | 169846 | 0 | 0 | 0 | 0 | 0 | 0 |

The L4 was active at 2026-12-09T15:35:02.929092+00:00. GPU utilization samples were [0, 0, 0]%. All evaluation processes had exited.

[Full-precision results](trainval_holdout_summary.json) · [SHA-256 receipts](SHA256SUMS) · [Refit inputs](refit_inputs.json) · [Session receipt](session.json)
