# GOAL ACHIEVED

The three training seeds use the same 4,500 validation images, including 4,054 ordinary spectra. A separate fresh process loads each resulting Keras checkpoint and evaluates the same validation-only stand-in. All training and timing runs use a Colab NVIDIA L4.

| Seed | Model | Trainable parameters | Ordinary errors | All errors | Overall accuracy | Ordinary calibrated NLL | Overall calibrated NLL |
|---:|---|---:|---:|---:|---:|---:|---:|
| 42 | Compact | 192,617 | 180 | 567 | 87.4000% | 0.171689 | 0.410529 |
| 42 | W48 | 318,953 | 184 | 571 | 87.3111% | 0.185541 | 0.456044 |
| 17 | Compact | 192,617 | 202 | 596 | 86.7556% | 0.180597 | 0.421424 |
| 17 | W48 | 318,953 | 203 | 600 | 86.6667% | 0.195179 | 0.473128 |
| 29 | Compact | 192,617 | 177 | 577 | 87.1778% | 0.174746 | 0.430148 |
| 29 | W48 | 318,953 | 180 | 578 | 87.1556% | 0.192405 | 0.479606 |
| All seeds | Compact | | **559** | **1,740** | 87.1111% | 0.175677 | 0.420700 |
| All seeds | W48 | | **567** | **1,749** | 87.0444% | 0.191042 | 0.469593 |

Before five-fold temperature calibration, mean ordinary and overall NLL were 0.477423 and 0.657026 for the compact model, and 0.255941 and 0.499480 for W48. Temperature scaling estimates how confidently the model should score its existing class choices. The reduced notebook predicts labels directly from the model outputs.

Applying the same Softplus output transform to archived W48 scores gives calibrated NLL of 0.178338 on ordinary images and 0.427814 overall. This control measures how much of the calibration change W48 can also obtain. The [score-transform experiment](../archived_score_transforms.json) records the seed-level values.

## Inference latency

Median milliseconds include input transfer, the model call, host transfer, class selection and string decoding. The benchmark warms each input size ten times and interleaves three blocks of 50 repetitions per model. The 1,024-image run uses eight batches of 128.

| Seed | Images | Compact (ms) | Archived W48 (ms) | Folded W48 (ms) |
|---:|---:|---:|---:|---:|
| 42 | 1 | 1.4679 | 1.7002 | 1.4689 |
| 42 | 1,024 | 25.2500 | 26.0740 | 25.7700 |
| 17 | 1 | 1.4685 | 1.7160 | 1.4511 |
| 17 | 1,024 | 25.2030 | 25.9840 | 25.8530 |
| 29 | 1 | 1.4477 | 1.6769 | 1.4369 |
| 29 | 1,024 | 25.3080 | 26.2560 | 25.9440 |

Folding W48 changed 0 / 0 / 1 predicted labels out of 4,500 on seeds 42 / 17 / 29. The original W48 checkpoints reproduced every archived validation label on all three seeds.

## Paired uncertainty

Positive differences favour the compact model. Intervals use 4,000 paired bootstrap samples of image groups. The three-seed intervals keep all predictions for each sampled group together. The two-sided exact McNemar tests compare the two directions of changed correctness.

| Seed | Subset | Fixed | Lost | McNemar p | 95% accuracy difference interval (percentage points) |
|---:|---|---:|---:|---:|---:|
| 42 | Ordinary | 8 | 4 | 0.38770 | [-0.049, +0.271] |
| 42 | Overall | 17 | 13 | 0.58466 | [-0.156, +0.333] |
| 17 | Ordinary | 8 | 7 | 1.00000 | [-0.173, +0.197] |
| 17 | Overall | 15 | 11 | 0.55720 | [-0.133, +0.311] |
| 29 | Ordinary | 9 | 6 | 0.60724 | [-0.123, +0.271] |
| 29 | Overall | 11 | 10 | 1.00000 | [-0.178, +0.222] |
| All seeds | Ordinary | | | | [-0.033, +0.173] |
| All seeds | Overall | | | | [-0.052, +0.193] |

## Independent notebook paths

| Seed | Cell 1 → 3 (s) | Cell 2 → 3 (s) | Reload differences | Path label differences |
|---:|---:|---:|---:|---:|
| 42 | 243.16 | 6.86 | 0/4,500 | 0/4,500 |
| 17 | 244.89 | 6.87 | 0/4,500 | 0/4,500 |
| 29 | 244.10 | 6.85 | 0/4,500 | 0/4,500 |

These runs used Python 3.13.16, Keras 3.13.2 and TensorFlow 2.21.0. The networks used float32 and deterministic operations. The load-path directory omitted the student dataset, and its process enforced a file-access check for that filename.

Each seed directory contains its matching model and reduced notebook. The filenames use the specification's example student ID. The [bundle manifest](bundle_sha256.json) identifies the exact bytes.

| Seed | Keras checkpoint | Three-code-cell notebook |
|---:|---|---|
| 42 | [Model](seed_42/s1234567_project1_model.keras) | [Notebook](seed_42/s1234567_project1_reduced_notebook.ipynb) |
| 17 | [Model](seed_17/s1234567_project1_model.keras) | [Notebook](seed_17/s1234567_project1_reduced_notebook.ipynb) |
| 29 | [Model](seed_29/s1234567_project1_model.keras) | [Notebook](seed_29/s1234567_project1_reduced_notebook.ipynb) |

The source architecture and canonical evaluator come from the project's Stage 7g and previous sub-200k experiments. The validation data informed model selection. Instructor evaluation remains separate. Experiment implementation and reporting received AI assistance.
