# L4 validation runs

Validation used 4,500 images, including 4,054 ordinary spectra. The prediction archive includes logits and predicted indices for both checkpoints. Model timing includes the input transfer, model call, host transfer, class selection and string decoding.

| Architecture or endpoint | Seed | Trainable | Ordinary errors | All errors | Overall accuracy | f/k · c/e · f/g | Calibrated ordinary NLL | Candidate ms, 1 / 1,024 | W48 ms, 1 / 1,024 | Reload mismatches, averaged / best |
|---|---:|---:|---:|---:|---:|---|---:|---|---|---|
| Central + packed full view | 42 | 196,385 | 235 | 630 | 86.00% | 59 / 13 / 22 | 0.220478 | 1.636 / 19.257 | 1.692 / 26.779 | 0 / 0 |
| Dense 40–72–160 | 42 | 197,657 | 200 | 592 | 86.84% | 54 / 10 / 14 | 0.195939 | 1.699 / 23.421 | 1.730 / 26.892 | 0 / 0 |
| Per-ring contrast | 42 | 198,017 | 214 | 599 | 86.69% | 65 / 10 / 13 | 0.194514 | 1.826 / 24.558 | 1.740 / 26.745 | 0 / 0 |
| Quadrant readout | 42 | 188,009 | 195 | 595 | 86.78% | 44 / 10 / 14 | 0.199894 | 1.715 / 23.291 | 1.679 / 26.851 | 0 / 0 |
| Rank 40 + fine-tuning | 42 | 195,305 | 189 | 577 | 87.18% | 52 / 13 / 11 | 0.188071 | 1.736 / 26.613 | 1.679 / 27.147 | 0 / 0 |
| Four frozen spatial filters | 42 | 195,201 | 191 | 575 | 87.22% | 48 / 7 / 14 | 0.186073 | 1.662 / 26.990 | 1.670 / 26.976 | 0 / 0 |
| Raw rank-40 projection | 42 | 195,305 | 184 | 573 | 87.27% | 46 / 13 / 12 | 0.188032 | 1.751 / 25.232 | 1.688 / 25.725 | 0 / 0 |
| Raw rank-40 projection | 17 | 195,305 | 200 | 598 | 86.71% | 48 / 11 / 16 | 0.196685 | 1.855 / 26.695 | 1.820 / 27.303 | 0 / 0 |
| Raw rank-40 projection | 29 | 195,305 | 179 | 579 | 87.13% | 44 / 12 / 13 | 0.196536 | 1.690 / 26.369 | 1.651 / 26.742 | 0 / 0 |

## Checkpoints and predictions

| Run and metrics | Weights | Validation predictions |
|---|---|---|
| [fovea_standard_s42](fovea_standard_s42.json) | [Averaged](fovea_standard_s42_swa_raw.keras) · [Best epoch](fovea_standard_s42_best.keras) | [NPZ](fovea_standard_s42_preds.npz) |
| [dense40_standard_s42](dense40_standard_s42.json) | [Averaged](dense40_standard_s42_swa_raw.keras) · [Best epoch](dense40_standard_s42_best.keras) | [NPZ](dense40_standard_s42_preds.npz) |
| [contrast_standard_s42](contrast_standard_s42.json) | [Averaged](contrast_standard_s42_swa_raw.keras) · [Best epoch](contrast_standard_s42_best.keras) | [NPZ](contrast_standard_s42_preds.npz) |
| [layout_standard_s42](layout_standard_s42.json) | [Averaged](layout_standard_s42_swa_raw.keras) · [Best epoch](layout_standard_s42_best.keras) | [NPZ](layout_standard_s42_preds.npz) |
| [rank40_standard_s42](rank40_standard_s42.json) | [Averaged](rank40_standard_s42_swa_raw.keras) · [Best epoch](rank40_standard_s42_best.keras) | [NPZ](rank40_standard_s42_preds.npz) |
| [basis4_standard_s42](basis4_standard_s42.json) | [Averaged](basis4_standard_s42_swa_raw.keras) · [Best epoch](basis4_standard_s42_best.keras) | [NPZ](basis4_standard_s42_preds.npz) |
| [rank40_project_s42](rank40_project_s42.json) | [Averaged](rank40_project_s42_swa_raw.keras) · [Best epoch](rank40_project_s42_best.keras) | [NPZ](rank40_project_s42_preds.npz) |
| [rank40_project_s17](rank40_project_s17.json) | [Averaged](rank40_project_s17_swa_raw.keras) · [Best epoch](rank40_project_s17_best.keras) | [NPZ](rank40_project_s17_preds.npz) |
| [rank40_project_s29](rank40_project_s29.json) | [Averaged](rank40_project_s29_swa_raw.keras) · [Best epoch](rank40_project_s29_best.keras) | [NPZ](rank40_project_s29_preds.npz) |

## Provenance

The experiment reuses the repository’s Stage 7g training recipe and five-fold temperature calibration. All eight training runs used Keras with the TensorFlow backend, float32 arithmetic and deterministic operations on one Colab NVIDIA L4. The seven seed-42 rows include two endpoints from the same rank-40 training run. The raw projection compresses the parent’s final eight-epoch average. The fine-tuned version averages its final eight student epochs. The projected best checkpoint uses the parent’s validation-best epoch. Seed 42 was packaged from archived parent weights after reproducing its metrics and initial projection from scratch in the same session. Seed 17 and seed 29 also verified the average directly in the smaller model’s coordinates.

The reduced-notebook execution check used the validation images and labels in the instructor file format. The experimental design, execution scripts, diagnostics and reporting received AI assistance.
