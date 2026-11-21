# COSC3007 Project 1 Decision and Experiment Log

Use this log to record architectural and modelling decisions, their rationale, and supporting sources. Keep code, experiment outputs, and execution details in the exploration notebook, and link to relevant evidence here. [Report requirements](project1_instructions.md#4-report-requirements) · [Rubric](rubrics.md)

## 2026-11-12 · Assignment and dataset review

### Decisions

- **Aim for HD across all three rubric criteria.** Track validation accuracy, trainable parameter count, and inference time when comparing models. Record the reasoning and evidence behind the final choice in the experimental notebook. [Rubric](rubrics.md)
- **Load `student_dataset.npz` directly in the notebook.** The archive contains `images.npy` and `labels.npy`, exposed as `images` and `labels` through `np.load`. `images[i]` is the 32×32 image paired with `labels[i]`. This follows the submission notebook’s expected input file. [Dataset ZIP on Google Drive](https://drive.google.com/file/d/1iFpbSBmSmGOfeQwzq95KhoC8u6u6jBwy/view?usp=drivesdk) · [Submission guidelines](project1_instructions.md#3-submission-guidelines)

### Verified observations

- Inspected the NumPy array headers and values in the archive. `images` has shape `(30000, 32, 32)` and dtype `float32`. The observed pixel range is `[0.0, 1.0]`. Each image has one grayscale channel.
- `labels` has shape `(30000,)` and contains nine one-character class labels. Counts are `a` 3,334, `b` 3,366, `c` 3,446, `d` 3,309, `e` 3,066, `f` 3,331, `g` 3,492, `h` 3,293, and `k` 3,363. [Dataset ZIP on Google Drive](https://drive.google.com/file/d/1iFpbSBmSmGOfeQwzq95KhoC8u6u6jBwy/view?usp=drivesdk)

### Open questions

- **Data quality.** What do representative images from each class look like? Are there duplicates, irrelevant images, or suspected mislabels? The specification flags possible label noise. The checks above cover array structure and counts. [Project specification](project1_instructions.md#1-overview)
- **Validation.** What split and seed will support fair comparisons? Check whether duplicate images affect how the split should be constructed. Reserve the instructor dataset for evaluation under the assignment protocol. [Project specification](project1_instructions.md#2-files-you-will-receive)
- **Baseline.** Which initial model will serve as the comparison point, and how will we measure its inference time? Architecture, preprocessing, and model selection are pending. [Rubric](rubrics.md)

## 2026-11-16 · Persistent dataset access for Colab

- **Decision:** Store the dataset as a ZIP in [RMIT Academic / COSC 3007 Deep Learning](https://drive.google.com/drive/folders/1K1eJwd4nd4hVjHwMIZnQpelrRDgnOiM_) so Colab sessions can reuse it without repeated uploads.
- **Source:** [student_dataset.zip](https://drive.google.com/file/d/1iFpbSBmSmGOfeQwzq95KhoC8u6u6jBwy/view?usp=drivesdk), containing the original assignment's unchanged `images.npy` and `labels.npy`.
- **Assistance to disclose:** AI-assisted dataset packaging, upload, and documentation.

## 2026-11-17 · Fixed validation protocol and duplicate grouping

- **Decision:** Use one fixed **70/15/15 training/validation/local-test split**, with split seed **42**. Use validation for model selection and reserve the local test until the recipe is frozen. This keeps a local check on selection optimism separate from the instructor's private evaluation.
- **Grouping policy:** Hash image content independently of labels to find exact duplicates. Conservatively keep the six reviewed, near-similar relationships together across transitive groups because their shared origin is uncertain; retain every original row and label. The bounded search does not establish that all near-duplicates have been found.
- **Reproducibility:** Reuse the saved row/group assignments across candidates. Changing grouping or partition membership requires a new protocol version and renewed comparisons. The original class order is fixed as `a, b, c, d, e, f, g, h, k`.
- **Evidence:** [Section 4 of the exploration notebook](project1_explorations.ipynb), [split metadata](artifacts/data_audit/split_metadata.json), and [review decisions](artifacts/data_audit/duplicate_review.csv).
- **Sources:** [Kapoor and Narayanan](https://pmc.ncbi.nlm.nih.gov/articles/PMC10499856/), [Barz and Denzler](https://arxiv.org/abs/1902.00423), and [StratifiedGroupKFold documentation](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.StratifiedGroupKFold.html).
- **Assistance to disclose:** AI-assisted audit implementation, structural image review, grouping, split construction, and visualization.

## 2026-11-18 · Baseline input scale and split reuse

- Use the supplied float32 pixel scale as the baseline starting point. Every training image spans 0 to 1 individually, so per-image min–max scaling would reproduce the same inputs. [Training EDA summary](artifacts/training_eda/summary.json)
- Prioritize a comparison that lets a convolution see the original 32×32 image before reducing resolution. Block averaging weakens fine texture, and the class mean images show different patterns around their common bright centre. Use validation to judge the accuracy and efficiency trade-off. [Class mean maps](artifacts/training_eda/class_spatial_maps.png) · [Downsampling distributions](artifacts/training_eda/class_downsampling.png)
- Treat per-image standardization and geometric augmentation as separate experimental choices. Brightness and contrast overlap across labels, while directional texture preferences differ. A flip or quarter-turn changes those preferences. [Intensity distributions](artifacts/training_eda/class_intensity_distributions.png) · [Direction comparisons](artifacts/training_eda/class_direction_distributions.png)
- Load the frozen assignments for every model comparison so that rerunning the exploration in a fresh Colab session cannot silently change which images are evaluated. Keep the original seed-42 allocation recipe for training from the supplied dataset in the reduced notebook. [Split metadata](artifacts/data_audit/split_metadata.json) · [Frozen manifest on Drive](https://drive.google.com/file/d/1WgriTBwrzvCWLMnPiGPCeT5I8FqKTKKg/view?usp=drivesdk)

## 2026-11-21 · Deep training EDA and visualization refinement

- **Decisions:**
  - Keep the supplied `[0, 1]` float32 pixel scale for the baseline and avoid naive per-pixel z-scoring because `(16, 16) ≡ 1.0` (`std = 0`) across all 21,000 training images.
  - Omit flip, 90° rotation, and shift augmentations from the baseline: centred H/V-flip reduces mean class-mean self-cosine to `0.47` (moving `f→h`, `g→b`, `h→k`, `k→h` closer to other classes), centred 90° rotation moves 8/9 class means to other classes (mean cosine `−0.23`), and uncentred flips shift the DC peak off `(16, 16)`.
  - Prioritize three EDA-motivated architectural experiments on the frozen split: (1) full-resolution `32×32` first convolution vs. early `2×2` pooling (which removes `17.0%` pixel variance and reduces 5-fold linear CV accuracy by `−6.7 pp`, `67.1% → 60.4%`), (2) frequency coordinate channels (CoordConv) or spatial-preserving heads vs. plain Global Average Pooling because class signal concentrates around `(16, 16)` (`max η² = 0.333` at `(15, 16)`, `r ≤ 12` peaks linear accuracy at `67.9%`), and (3) a lossless `17×32` half-plane or symmetry-aware efficiency ablation exploiting exact 180° FFT centrosymmetry (`max |Δ| < 1e-14`, 514/1,024 unique pixels).
  - Retain all 21,000 training images for the baseline: every image passes validity and radial-decay checks, and the three highest PCA-64 residual images retain structured high-frequency ring patterns. Test label smoothing for potential label noise (`3.8%` high-confidence linear disagreements) and defer error and mislabel auditing until after a CNN is trained, paying particular attention to the `f ↔ k` pair.
- **Evidence:** [Sections 4.2.3 and 5 of the exploration notebook](project1_explorations.ipynb), [Training EDA summary](artifacts/training_eda/summary.json), [Spectral discriminative profile](artifacts/training_eda/spectral_discriminative_profile.png), [Direction & transform check](artifacts/training_eda/class_direction_distributions.png), and [Linear separability probe](artifacts/training_eda/class_separability_probe.png).
- **Assistance to disclose:** AI-assisted training EDA probes (centrosymmetry, ANOVA $\eta^2$, class-mean transform check, PCA residual check, training-only 5-fold LDA), visualization refinement, wording pass, and notebook updates.

## Template for future entries

For each dated decision, record:

- Architectural or modelling decision
- Rationale and alternatives considered
- Supporting evidence linked from the exploration notebook
- Sources to cite and assistance to disclose
