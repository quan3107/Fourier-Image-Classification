# GOAL NOT ACHIEVED

The three training seeds use the same 4,500 validation images, including 4,054 ordinary spectra. A separate fresh process loads each resulting Keras checkpoint and evaluates the same validation-only stand-in. All training and timing runs use a Colab NVIDIA L4.

| Seed | Model | Trainable parameters | Ordinary errors | All errors | Overall accuracy | Ordinary calibrated NLL | Overall calibrated NLL |
|---:|---|---:|---:|---:|---:|---:|---:|
| 42 | Compact | 196,937 | 182 | 570 | 87.3333% | 0.174392 | 0.417416 |
| 42 | W48 | 318,953 | 184 | 571 | 87.3111% | 0.185541 | 0.456044 |
| 17 | Compact | 196,937 | 203 | 598 | 86.7111% | 0.183090 | 0.425917 |
| 17 | W48 | 318,953 | 203 | 600 | 86.6667% | 0.195179 | 0.473128 |
| 29 | Compact | 196,937 | 181 | 581 | 87.0889% | 0.180970 | 0.446101 |
| 29 | W48 | 318,953 | 180 | 578 | 87.1556% | 0.192405 | 0.479606 |
| All seeds | Compact | | **566** | **1,749** | 87.0444% | 0.179484 | 0.429811 |
| All seeds | W48 | | **567** | **1,749** | 87.0444% | 0.191042 | 0.469593 |

Before five-fold temperature calibration, mean ordinary and overall NLL were 0.401446 and 0.594197 for the compact model, and 0.255941 and 0.499480 for W48. Temperature scaling estimates how confidently the model should score its existing class choices. The reduced notebook predicts labels directly from the model outputs.

Applying the same Softplus output transform to archived W48 scores gives calibrated NLL of 0.178338 on ordinary images and 0.427814 overall. This control measures how much of the calibration change W48 can also obtain. The [score-transform experiment](../archived_score_transforms.json) records the seed-level values.

## Inference latency

Median milliseconds include input transfer, the model call, host transfer, class selection and string decoding. The benchmark warms each input size ten times and interleaves three blocks of 50 repetitions per model. The 1,024-image run uses eight batches of 128.

| Seed | Images | Compact (ms) | Archived W48 (ms) | Folded W48 (ms) |
|---:|---:|---:|---:|---:|
| 42 | 1 | 1.5598 | 1.6974 | 1.4585 |
| 42 | 1,024 | 25.3530 | 25.8840 | 25.5150 |
| 17 | 1 | 1.5053 | 1.6613 | 1.4158 |
| 17 | 1,024 | 25.6940 | 26.2230 | 25.9960 |
| 29 | 1 | 1.5423 | 1.6827 | 1.4802 |
| 29 | 1,024 | 25.6750 | 26.0120 | 25.7820 |

Folding W48 changed 0 / 0 / 1 predicted labels out of 4,500 on seeds 42 / 17 / 29. The primary comparisons use the original W48 checkpoint for each seed.

## Paired uncertainty

Positive differences favour the compact model. Intervals use 4,000 paired bootstrap samples of image groups. The three-seed intervals keep all predictions for each sampled group together. The two-sided exact McNemar tests compare the two directions of changed correctness.

| Seed | Subset | Fixed | Lost | McNemar p | 95% accuracy difference interval (percentage points) |
|---:|---|---:|---:|---:|---:|
| 42 | Ordinary | 3 | 1 | 0.62500 | [-0.049, +0.148] |
| 42 | Overall | 4 | 3 | 1.00000 | [-0.089, +0.133] |
| 17 | Ordinary | 0 | 0 | 1.00000 | [+0.000, +0.000] |
| 17 | Overall | 2 | 0 | 0.50000 | [+0.000, +0.111] |
| 29 | Ordinary | 1 | 2 | 1.00000 | [-0.123, +0.049] |
| 29 | Overall | 2 | 5 | 0.45312 | [-0.178, +0.044] |
| All seeds | Ordinary | | | | [-0.033, +0.049] |
| All seeds | Overall | | | | [-0.059, +0.059] |

## Independent notebook paths

| Seed | Cell 1 → 3 (s) | Cell 2 → 3 (s) | Reload differences | Path label differences |
|---:|---:|---:|---:|---:|
| 42 | 246.64 | 6.92 | 0/4,500 | 0/4,500 |
| 17 | 246.59 | 6.86 | 0/4,500 | 0/4,500 |
| 29 | 246.38 | 6.88 | 0/4,500 | 0/4,500 |

These runs used Python 3.13.16, Keras 3.13.2 and TensorFlow 2.21.0. The networks used float32 and deterministic operations. The load-path directory omitted the student dataset, and its process enforced a file-access check for that filename.

The source architecture and canonical evaluator come from the project's Stage 7g and previous sub-200k experiments. The validation data informed model selection. Instructor evaluation remains separate. Experiment implementation and reporting received AI assistance.
