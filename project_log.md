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

## 2026-11-23 · Section 6 baseline CNN (`M0_baseline`) trained on Colab L4

- **Decision:** Established `M0_baseline` (`24 → 48 → 96`, 3-stage stride-1 `32×32 → 16×16 → 8×8` CNN, GAP head, `79,329` trainable / `480` non-trainable parameters) trained on raw `[0, 1]` inputs with `AdamW` (`wd=1e-4`), `CosineDecay(alpha=0.01)` for `60` epochs, batch size `128`, unweighted `SparseCategoricalCrossentropy(from_logits=True)`, and no geometric augmentations. Locked `BASELINE_LR = 2e-3` from a 3-rate screening sweep (`1e-3`, `2e-3`, `3e-3`) on the frozen split.
- **Hardware & environment:** Google Colab NVIDIA L4 (`23,034 MiB`), Python `3.13.16`, TensorFlow `2.21.0`, Keras `3.13.2` (TF backend), CUDA `12.5.1`, cuDNN `9`, `float32`, deterministic ops enabled.
- **Verified validation results (`n = 4,500`, `test_idx` untouched):**
  - Majority class (`g`): `11.67%`
  - LDA (`514` unique centrosymmetric pixels): `67.11%` (matching `67.09%` training OOF)
  - `M0_lr1e3`: `83.42%` (best ep `58`, `val_loss 0.7870`, `tr_acc 99.12%`, `f 76.4%`, `k 80.8%`, `125.8 s`)
  - `M0_lr2e3`: **`83.67%`** (best ep `57`, `val_loss 0.9868`, `min_val_loss 0.7189` at ep `24`, `tr_acc 99.86%`, `f 79.6%`, `k 78.9%`, `120.1 s`)
  - `M0_lr3e3`: `83.58%` (best ep `54`, `val_loss 1.0537`, `tr_acc 99.85%`, `f 78.6%`, `k 79.1%`, `120.3 s`)
- **Diagnostic takeaway:** Strong `+16.56 pp` gain over linear LDA, confirming convolutional filters resolve nonlinear phase-shifting fringes, but a `16.19 pp` train-to-validation gap and rising late-epoch cross-entropy (`0.7189 → 0.9868`) indicate heavy overconfident memorization, while `k` (`78.9%`) and `f` (`79.6%`) remain the hardest classes. Strictly GPU benchmarking on Colab L4 locked in for Sections 7–9.
- **Evidence:** [Section 6 of the exploration notebook](project1_explorations.ipynb), [baseline learning curves](artifacts/experiments/baseline/baseline_learning_curves.png), [M0_lr2e3 record](artifacts/experiments/baseline/M0_lr2e3.json).
- **Assistance to disclose:** AI-assisted baseline architecture design, Colab CLI orchestration, delegated training monitoring (`gpt-6.2-sol`), prose refinement, and output synchronization.

## 2026-11-23 · Evaluation framework and progressive refinement protocol

- **Decisions:**
  - **Strictly GPU benchmarking on Google Colab NVIDIA L4:** All training runs and standardized inference-latency benchmarks (`N = 1` single-image latency and `N = 1,024` batched throughput at internal batch size `128`, `10` warm-up calls + `3 × 50` interleaved timed calls on end-to-end `predict_fn`) execute on a single Colab NVIDIA L4 GPU (`30.3 TFLOPS` FP32 at `~1.9 CU/hr`, selected over T4, A100, and G4 after comparing compute, bandwidth, and launch overhead for an `86 MB` `32×32` `float32` CNN).
  - **Uncertainty separation:** Screen sequential candidates with fixed seed `42` on the `4,500`-image validation split (`test_idx` strictly locked until Section 11 freeze), then repeat `M0_baseline` and the top `1–2` finalists across `3` fixed training seeds (`42, 17, 29`) alongside a `2,000`-resample paired group bootstrap on validation to separate training variance from finite-sample uncertainty.
  - **Sequential progression (`M0 → M1 → M2 → M3 → M4`):** Replace shotgun parallel screening with bottleneck-driven staged refinement, promoting each verified winner before designing the next stage: Stage 1 addresses `M0`'s `16.2 pp` overfitting gap (`label smoothing`, `weight decay + SpatialDropout2D`, geometry-safe `Mixup`), Stage 2 tests Fourier position awareness (`CoordConv`, compact spatial pooling, early-pool control), Stage 3 refines compact backbone capacity, and Stage 4 optimizes efficiency via `180°` half-plane symmetry and pruning.
- **Evidence:** [Section 6 learning curves](artifacts/experiments/baseline/baseline_learning_curves.png) and [evaluation/rubric alignment](rubrics.md).
- **Assistance to disclose:** AI-assisted evaluation-protocol design, GPU hardware specification comparison, and progressive ablation planning.

## 2026-11-23 · Stage 1a (`M0 → M1a`): Label smoothing promoted (`ε = 0.10`)

- **Decision:** Tested `ε = 0.05` (`M1a_ls005`) and `ε = 0.10` (`M1a_ls010`) on `M0_lr2e3` (`79,329` trainable params, `lr = 2e-3`, `60` epochs, seed `42`, Colab NVIDIA L4) and **promoted `M1a_ls010` (`ε = 0.10`)** as the new reference model.
- **Verified validation results (`n = 4,500`, `test_idx` untouched):**
  - `M0_lr2e3` (`ε = 0.00`): `83.67%` val acc, `0.9868` hard val loss, `99.86%` train acc (`16.19 pp` gap), `f 79.6% / k 78.9%`
  - `M1a_ls005` (`ε = 0.05`): `83.78%` val acc (`+0.11 pp`), `0.6231` hard val loss, `99.85%` train acc (`16.07 pp` gap), `f 77.6% / k 78.7%`, `128.1 s`
  - **`M1a_ls010` (`ε = 0.10`)**: **`84.47%`** val acc (**`+0.80 pp`**), **`0.6134`** hard val loss (**`−37.8%`**), `99.71%` train acc (`15.24 pp` gap), `f 78.0% / k 79.6%`, `b 82.7% → 86.5%`, `120.4 s`
- **Diagnostic takeaway:** Label smoothing decisively solved late-epoch logit overconfidence at zero parameter or latency cost, improving 7/9 classes, yet training accuracy remains `99.71%` (`15.24 pp` gap). Next step (Stage 1b) targets input/feature memorization directly (geometry-safe Mixup and/or stronger weight decay + `SpatialDropout2D`) on top of `M1a_ls010`.
- **Evidence:** [Section 7.1 of the exploration notebook](project1_explorations.ipynb), [Stage 1a figure](artifacts/experiments/stage1_ls/stage1_ls_curves.png), [M1a_ls010 record](artifacts/experiments/stage1_ls/M1a_ls010.json).
- **Assistance to disclose:** AI-assisted Stage 1a design, Colab L4 execution, delegated monitoring (`gpt-6.2-sol`), figure polish, and notebook synchronization.

## 2026-11-23 · Stage 1b (`M1a → M1b`): Geometry-safe Mixup promoted (`α = 0.2`)

- **Decision:** Tested deterministic batch-level Mixup (`α = 0.2` and `α = 0.4`, preserving `(16, 16) ≡ 1.0`, exact `180°` FFT centrosymmetry, and class orientations) on top of `M1a_ls010` (`ε = 0.10`, `79,329` trainable params, `lr = 2e-3`, `60` epochs, seed `42`, Colab NVIDIA L4) and **promoted `M1b_mixup02` (`α = 0.2`)** as the Stage 1 champion.
- **Verified validation results (`n = 4,500`, `test_idx` untouched):**
  - `M1a_ls010` (`α = 0.0`, reference): `84.47%` val acc (ep `50–60` mean `84.22%`), `0.6134` hard val loss, `15.24 pp` gap (`99.71%` train acc), `f 78.0% / k 79.6%`
  - **`M1b_mixup02` (`α = 0.2`)**: **`85.47%`** val acc (**`+1.00 pp`** vs `M1a`, **`+1.80 pp`** vs `M0`; ep `50–60` mean `84.98%`), **`0.4923`** hard val loss (**`−50.1%`** vs `M0`), **`5.27 pp`** clean gap (`90.74%` clean train acc at ep `25`), `f 79.0% / k 81.4%`, `150.9 s`
  - `M1b_mixup04` (`α = 0.4`): `85.20%` val acc (`+0.73 pp`; ep `50–60` mean `84.99%`), `0.5403` hard val loss, `10.69 pp` clean gap (`95.89%` clean train acc at ep `54`), `f 80.4% / k 80.4%`, `146.8 s`
- **Diagnostic takeaway:** Combining label smoothing (`ε = 0.10`) with geometry-safe Mixup (`α = 0.2`) resolved Stage 1's overfitting bottleneck (`16.2 pp → 5.3 pp` gap, `0.9868 → 0.4923` hard val loss, `+1.80 pp` accuracy) at zero parameter or inference latency cost, while stabilizing early convergence. Ready to proceed to Stage 2 (`M1b → M2`): Fourier position awareness (CoordConv `(u, v, r)` and compact spatial-preserving head vs. plain GAP).
- **Evidence:** [Section 7.2 of the exploration notebook](project1_explorations.ipynb), [Stage 1b figure](artifacts/experiments/stage1_mixup/stage1_mixup_curves.png), [M1b_mixup02 record](artifacts/experiments/stage1_mixup/M1b_mixup02.json).
- **Assistance to disclose:** AI-assisted Mixup dataset design, Colab L4 execution, delegated monitoring (`gpt-6.2-sol`), figure polish, and notebook synchronization.

## 2026-11-23 · Stage 1c (`M1b → M1c`): AdamW weight decay ablation (null gain; Stage 1 closed)

- **Decision:** Tested stronger decoupled `AdamW` weight decay (`1e-3` in `M1c_wd1e3` and `3e-3` in `M1c_wd3e3`) on top of `M1b_mixup02` (`wd = 1e-4`, `α = 0.2`, `ε = 0.10`, `79,329` trainable params, `60` epochs, seed `42`, Colab NVIDIA L4). **Kept `M1b_mixup02` (`wd = 1e-4`, `85.47%`) as the Stage 1 champion** and closed Stage 1 regularization tuning.
- **Verified validation results (`n = 4,500`, `test_idx` untouched):**
  - **`M1b_mixup02` (`wd = 1e-4`, retained)**: **`85.47%`** val acc (ep `25`; ep `50–60` mean `84.98%`), **`0.4923`** hard val loss, **`5.27 pp`** clean gap, smoothed val loss drift `+0.0303`, `f 79.0% / k 81.4%`
  - `M1c_wd1e3` (`wd = 1e-3`): `85.42%` val acc (`−0.04 pp`, ep `58`; ep `50–60` mean `85.26%`), `0.5493` hard val loss, `12.24 pp` clean gap, smoothed val loss drift `−0.0192`, `f 80.0% / k 80.8%`, `147.8 s`
  - `M1c_wd3e3` (`wd = 3e-3`): `85.42%` val acc (`−0.04 pp`, ep `43`; ep `50–60` mean `85.19%`), `0.5615` hard val loss, `9.55 pp` clean gap, smoothed val loss drift `−0.0007`, `f 82.8% / k 76.5%`, `142.7 s`
- **Diagnostic takeaway:** Stronger weight decay eliminated the epoch `25 → 60` validation-loss drift and nudged the late plateau slightly (`+0.28 pp`), yet all three weight decays stalled at `85.42%–85.47%` with worse calibration and wider clean gaps at late checkpoints (`0.549–0.562` vs `0.4923`). This confirms the `~85.5%` plateau is an architectural ceiling of the plain GAP backbone, motivating Stage 2 (Fourier position awareness: CoordConv `(u, v, r)` and compact spatial-preserving pooling).
- **Evidence:** [Section 7.3 of the exploration notebook](project1_explorations.ipynb), [Stage 1c figure](artifacts/experiments/stage1_wd/stage1_wd_curves.png), [M1c_wd1e3 record](artifacts/experiments/stage1_wd/M1c_wd1e3.json).
- **Assistance to disclose:** AI-assisted weight-decay ablation design, Colab L4 execution, delegated monitoring (`gpt-6.2-sol`), and notebook/log updates.

## 2026-11-23 · Stage 2a (`M1b → M2a`): Centrosymmetry-aware CoordConv promoted (`M2a_coord5`)

- **Decision:** Prepended deterministic `FreqCoords2D` coordinate channels centred at `(16, 16)` to `M1b_mixup02` (`ε = 0.10`, Mixup `α = 0.2`, `wd = 1e-4`, `lr = 2e-3`, `60` epochs, seed `42`, Colab NVIDIA L4), comparing `(u, v, r)` (`M2a_coord3`, `79,977` params) and `180°`-periodic `(u, v, r, cos 2θ, sin 2θ)` (`M2a_coord5`, `80,409` params). **Promoted `M2a_coord5` (`85.69%`)** into Stage 2b.
- **Verified validation results (`n = 4,500`, `test_idx` untouched):**
  - `M1b_mixup02` (no coords, `79,329` params): `85.47%` peak (ep `25`), `84.98%` ep `50–60` mean, `0.4923` hard val loss, `f 79.0% / k 81.4%`
  - `M2a_coord3` (`u, v, r`, `79,977` params): `85.53%` peak (`+0.07 pp`, ep `50`), `85.27%` ep `50–60` mean (`+0.29 pp`), `0.5248` hard val loss, `f 77.6% / k 82.4%`, `145.9 s`
  - **`M2a_coord5` (`u, v, r, cos 2θ, sin 2θ`, `80,409` params)**: **`85.69%`** peak (**`+0.22 pp`** vs `M1b`, **`+2.02 pp`** vs `M0`, ep `55`), **`85.49%`** ep `50–60` mean (**`+0.51 pp`**), `0.5337` hard val loss, `f 81.6% (+2.6 pp) / k 81.0%`, `141.0 s`
- **Diagnostic takeaway:** Adding `180°`-periodic angular channels lifted the converged validation plateau by `+0.51 pp` and boosted orientation-defined classes (`f +2.6 pp`, `e +2.2 pp`, `c +1.9 pp`) for only `+1,080` weights, yet Global Average Pooling still collapses the `8×8` feature map uniformly. Next step (Stage 2b) tests compact spatial-preserving heads against GAP.
- **Evidence:** [Section 7.4 of the exploration notebook](project1_explorations.ipynb), [Stage 2a figure](artifacts/experiments/stage2_coord/stage2_coord_curves.png), [M2a_coord5 record](artifacts/experiments/stage2_coord/M2a_coord5.json).
- **Assistance to disclose:** AI-assisted `FreqCoords2D` layer design, Colab L4 execution, delegated monitoring (`gpt-6.2-sol`), and notebook/log updates.

## 2026-11-23 · Stage 2b (`M2a → M2b`): Spatial-preserving heads vs. GAP (GAP retained; Stage 2 closed)

- **Decision:** Replaced `GlobalAveragePooling2D` on `M2a_coord5` (`80,409` params, `85.69%`) with learned `8×8` depthwise spatial pooling (`M2b_dw_pool`, `86,745` params) and a `4×4×24` flattened grid head (`M2b_grid4_head`, `85,353` params) under identical Mixup (`α = 0.2`), label smoothing (`ε = 0.10`), `wd = 1e-4`, `60` epochs, seed `42`, Colab NVIDIA L4. **Retained GAP (`M2a_coord5`, `85.69%`)** as Stage 2 champion and closed Stage 2 position-awareness experiments.
- **Verified validation results (`n = 4,500`, `test_idx` untouched):**
  - **`M2a_coord5` (GAP, retained)**: **`85.69%`** peak (`85.49%` ep `50–60` mean), `80,409` params, `0.5337` hard val loss, `f 81.6% / k 81.0%`, `141.0 s`
  - `M2b_dw_pool` (`8×8` depthwise): `85.11%` peak (`−0.58 pp`; `84.74%` plateau), `86,745` params, `0.5227` hard val loss, `f 80.6% / k 78.5%`, `163.2 s`
  - `M2b_grid4_head` (`4×4×24` grid): `85.58%` peak (`−0.11 pp`; `85.38%` plateau), `85,353` params, `0.5092` hard val loss, `f 80.0% / k 79.1%`, `162.5 s`
- **Diagnostic takeaway:** Once `(u, v, r, cos 2θ, sin 2θ)` are injected at the input, convolutional filters already condition on frequency position, so GAP preserves shift tolerance across phase-varying fringes while rigid spatial heads hurt `f` and `k` and add ~5k–6k parameters + ~22 s training overhead. Ready for Stage 3 (`M2a_coord5 → M3`): modernizing the convolutional backbone (residual connections, Squeeze-and-Excitation channel attention, deeper multi-scale receptive field).
- **Evidence:** [Section 7.5 of the exploration notebook](project1_explorations.ipynb), [Stage 2b figure](artifacts/experiments/stage2_head/stage2_head_curves.png), [M2b_grid4_head record](artifacts/experiments/stage2_head/M2b_grid4_head.json).
- **Assistance to disclose:** AI-assisted spatial-head design, Colab L4 execution, delegated monitoring (`gpt-6.2-sol`), and notebook/log updates.

## 2026-11-23 · Mid-course validation error diagnostic (`M2a_coord5` vs. `M0_lr2e3`) & adversarial reviews

- **Decision:** Before scaling to deeper backbones, ran an independent adversarial review (`gemini-4-neon`, `xhigh`) of Stages 1–2 and executed a validation-only error diagnostic on `M2a_coord5` (`85.69%`) versus `M0_lr2e3` (`83.67%`) across the frozen validation split (`n = 4,500`, `test_idx` untouched).
- **Verified validation results (`n = 4,500`):**
  - **Paired McNemar test:** `3,642` both correct, `521` both wrong, `214` newly fixed by `M2a_coord5`, `123` newly missed (`+2.02 pp`, exact two-sided `p = 8.17e-7` between these two checkpoints).
  - **Error confidence profile (`644` errors, `14.31%`):** Median maximum softmax probability `0.8855` on correct predictions vs `0.3299` (`75th` pct `0.4541`) on errors; `16` errors (`2.48%` of errors, `0.36%` of val) exceed `P_max > 0.85` and `10` (`1.55%`) exceed `0.90` (`0` errors `> 0.85` in classes `a, d, g, h`). Because `ε = 0.10` label smoothing (clean target `0.9111`) and Mixup compress predicted probabilities, these counts establish low model confidence on errors without bounding true label noise.
  - **Confusion structure:** Class `f` (`precision 0.747`, `recall 0.816`, `F1 0.780`) is predicted `546` times against `500` supplied `f` labels (`138` false positives broadly across all classes; 7 of top 10 directed confusions predict `f`). **`f ↔ k`** alone accounts for `69` errors (`10.7%` of all mistakes: `35` `f→k` [`7.0%`], `34` `k→f` [`6.7%`]), followed by `f ↔ g` (`31`), `c ↔ f` (`29`), `h ↔ k` (`23`), and `a ↔ f` (`22`). All seven other classes achieve `F1 = 0.860–0.884`. Even fixing all `69` `f ↔ k` errors reaches `87.22%`; reaching `90%` requires `194` net corrections (`≥125` outside `f ↔ k`).
- **Diagnostic takeaway:** Remaining errors are broad and low-confidence, with `f` absorbing false positives across classes. On a `train_idx`-only split (`16,800 / 4,200`), `f` and `k` are the 2nd-closest class pair by mean spectrum with nearly identical radial anisotropy (`0.164` vs `0.162`), while specific central frequencies such as `(14, 16)` separate them (`0.727` vs `0.646` median). Broad accuracy gains therefore require richer global frequency-spacing representations before uniform pooling.
- **Evidence:** [Section 7.6 of the exploration notebook](project1_explorations.ipynb), [Diagnostic figure](artifacts/experiments/stage2_diag/m2a_error_diagnostic.png) *(uniform row-normalized `%` annotations verified bit-for-bit against saved `M2a_coord5.keras`)*, [Diagnostic JSON](artifacts/experiments/stage2_diag/m2a_error_diagnostic.json).
- **Assistance to disclose:** AI-assisted adversarial reviews (`gemini-4-neon`, `gpt-6.2-astra`), diagnostic script design, Colab L4 execution, delegated monitoring (`gpt-6.2-sol`), and notebook/log updates.

## 2026-11-23 · Training-harness reset (Recipe v2) & Colab NVIDIA L4 GPU forward timing baseline

- **Decision:** Tested a reset training harness (**Recipe v2**: `5`-epoch linear warmup, `BN(momentum=0.90)`, `AdamW(weight_decay=1e-2, exclude_from_weight_decay=["bias","bn","gamma","beta"], use_ema=True, ema_momentum=0.99)`, `80` epochs with `10`-epoch clean Mixup cooldown, converged epoch-80 EMA + batch-averaged BN-stat refresh) on fixed `M2a_coord5` (`80,409` trainable params) at `ε = 0.00` and `ε = 0.05`, and recorded Colab NVIDIA L4 GPU batched forward-logit timing (`N = 1` and `N = 1,024` across 8 chunks of `128`, synchronizing the final chunk; excludes label decoding). **Retained `M2a_coord5` v1 (`85.69%` best raw, `85.47%` final raw) as reference**.
- **Verified validation & L4 GPU forward timing results (`n = 4,500`, `test_idx` untouched):**
  - `M0_lr2e3` (v1, `79,329` params): `83.67%` best raw (`83.58%` final raw), `0.9868` hard val loss, L4 `N = 1`: `1.49 ms` (IQR `0.05 ms`), `N = 1,024`: `13.42 ms` (IQR `0.50 ms`, `76,318 imgs/s`)
  - **`M2a_coord5` (v1, `ε = 0.10`, `80,409` params, retained)**: **`85.69%`** best raw (`85.47%` final raw; `85.50%` final-5 raw mean), **`0.5337`** hard val loss, `11.02 pp` clean gap, `f 81.6% / k 81.0%`, L4 `N = 1`: `1.47 ms` (IQR `0.05 ms`), `N = 1,024`: `13.36 ms` (IQR `0.32 ms`, `76,637 imgs/s`)
  - `M2v2_ls000` (v2, `ε = 0.00`, `80,409` params): `84.27%` ep-80 EMA (`84.13%` final raw, `84.20%` EMA pre-refresh), `0.5484` hard val loss, `15.00 pp` clean gap (`99.26%` clean train), `f 77.6% / k 77.1%`, L4 `N = 1`: `1.44 ms`, `N = 1,024`: `15.82 ms` (`64,741 imgs/s`), `196.9 s`
  - `M2v2_ls005` (v2, `ε = 0.05`, `80,409` params): `85.11%` ep-80 EMA (`85.09%` final raw, `85.18%` EMA pre-refresh), `0.5454` hard val loss, `14.18 pp` clean gap (`99.30%` clean train), `f 79.6% / k 79.6%`, L4 `N = 1`: `1.47 ms`, `N = 1,024`: `13.83 ms` (`74,070 imgs/s`), `191.8 s`
- **Diagnostic takeaway:** (1) Within Recipe v2, label smoothing `ε = 0.00 → 0.05` isolated a `+0.84 pp` gain (`84.27% → 85.11%`), motivating restoration of `ε = 0.10` in Recipe v2.1; (2) disabling Mixup at epoch `71` gave an immediate loss drop (`0.7500 → 0.7329` on `ls005`, `+0.18 pp` step; `+0.28 pp` 10-ep mean shift), after which 10 unmixed epochs drove clean train accuracy to `99.3%` and pushed validation loss back to `0.7507`; (3) note Keras 3.13.2 applies EMA inside `fit()` so saved JSON field `raw_final_val_acc` measures EMA before BN refresh (`history[-1]` is true raw epoch 80), and finalists will be timed back-to-back in one L4 session using true end-to-end `predict_fn`.
- **Evidence:** [Section 7.7 of the exploration notebook](project1_explorations.ipynb), [Recipe v2 figure](artifacts/experiments/stage2_recipe_v2/stage2_recipe_v2_curves.png), [M2v2_ls005 record](artifacts/experiments/stage2_recipe_v2/M2v2_ls005.json), [M0 GPU timing](artifacts/experiments/stage2_recipe_v2/m0_gpu_timing.json).
- **Assistance to disclose:** AI-assisted Recipe v2 harness and GPU timing design, Colab L4 execution, delegated monitoring (`gpt-6.2-sol`), critical audit (`gpt-6.2-astra`), and notebook/log updates.

## 2026-11-24 · Stage 3a (`M2 → M3a`): Calibrated Recipe v2.1 & learnable log-magnitude decompression (`LogDecompress2D`)

- **Decision:** Tested calibrated **Recipe v2.1** (`ε = 0.10`, `wd = 3e-3` excluding bias/BN/beta, `5`-epoch warmup, `BN(momentum=0.90)`, `75` Mixup epochs + `5`-epoch clean cooldown, epoch-80 EMA + BN-stat refresh) on fixed `M2a_coord5` (`M2v21_ctrl`, `80,409` params) and appended in-graph learnable exponential decompression `D(β) = (exp(β·S) − 1) / (exp(β) − 1)` at one scale (`M3a_decomp1`, `β_init = 6.0`, `80,626` params) and two scales (`M3a_decomp2`, `β_init = (3.0, 6.0)`, `80,843` params) on Colab NVIDIA L4 (seed `42`). **Kept `M2a_coord5` v1 as screening reference and retained `M3a_decomp2` as a lightweight candidate** pending multi-seed verification.
- **Verified validation & L4 GPU forward timing results (`n = 4,500`, `test_idx` untouched):**
  - `M2v21_ctrl` (Recipe v2.1 control, `80,409` params): `85.31%` ep-80 EMA (`85.24%` final raw, `85.28%` final-5 raw mean, `85.20%` EMA pre-refresh, `0.5502` hard cross-entropy, `13.52 pp` gap, `f 81.0% / k 80.4%`), L4 `N = 1`: `1.45 ms (0.04)`, `N = 1,024`: `15.90 ms (0.44)` (`64,406 imgs/s`), `204.8 s`
  - `M3a_decomp1` (`β → 4.48`, `80,626` params): `85.20%` ep-80 EMA (`85.22%` final raw, `85.27%` EMA pre-refresh, `0.5438` hard cross-entropy, `12.81 pp` gap, `f 80.8% / k 80.2%`), L4 `N = 1`: `1.55 ms (0.06)`, `N = 1,024`: `14.69 ms (0.51)` (`69,719 imgs/s`), `212.4 s`
  - **`M3a_decomp2` (`β → 2.80, 4.68`, `80,843` params)**: **`85.49%`** ep-80 EMA (**`+0.18 pp` / `+8` images** vs `M2v21_ctrl`, `85.56%` final raw, `85.55%` final-5 raw mean, `85.67%` best raw, **`0.5285`** hard cross-entropy, **`12.24 pp`** gap, `f 80.2% [−4 imgs] / k 81.0% [+3 imgs]`), L4 `N = 1`: `1.55 ms (0.06)`, `N = 1,024`: `14.68 ms (0.33)` (`69,751 imgs/s`), `214.5 s`
- **Diagnostic takeaway & revised roadmap (post `gpt-6.2-astra` review):** (1) On matched endpoints (`final raw`: `85.47%` v1 vs `85.24%` v2.1; `final-5 mean`: `85.50%` vs `85.28%`), the single-seed v1–v2.1 difference is `0.22–0.23 pp` (~10 images), while EMA BN-refresh shifts were small (`+0.11, −0.07, −0.02 pp`); (2) `LogDecompress2D` gave `+15.64 pp` on `train_idx` 1-NN (`67.81% → 83.45%`) by re-weighting bright central pixels, whereas a CNN already learns nonlinear intensity filters so its incremental gain (`+0.18 pp`, lower hard NLL `0.5285`) is modest; (3) cross-session L4 `N = 1,024` timing for the identical `80,409`-param model spanned `13.36–15.90 ms`, confirming finalists must be benchmarked back-to-back in one session; (4) next steps follow a disciplined efficiency-first sequence: settle v1 vs v2.1 across seeds `42, 17, 29`, test a compact `~4.8k`-param `17×17` `irfft2d(ifftshift(D₆(S)²))` spatial-lag branch (which fixed `115` `train_idx` queries missed by spectral 1-NN) against an equal-parameter `17×17` spectral-power-crop control, and isolate global `32×32` RF with one residual depthwise conv (`+864` weights) before scaling to `170k+` ResNet-SE.
- **Evidence:** [Section 7.8 of the exploration notebook](project1_explorations.ipynb), [Stage 3a figure](artifacts/experiments/stage3a_decomp/stage3a_decomp_curves.png), [M3a_decomp2 record](artifacts/experiments/stage3a_decomp/M3a_decomp2.json).
- **Assistance to disclose:** AI-assisted `LogDecompress2D` design, Colab L4 execution, delegated monitoring (`gpt-6.2-sol`), critical analysis audit (`gpt-6.2-astra`), figure polish, and notebook/log updates.

## 2026-11-25 · Multi-seed recipe reference check (Step 1: Recipe v1 vs. v2.1 across seeds `42, 17, 29`)

- **Decision:** Executed Step 1 of the Astra 6.2 plan on fixed `M2a_coord5` (`80,409` trainable params) across seeds `42, 17, 29` on Colab NVIDIA L4 (reusing seed `42` and training seeds `17, 29`), comparing Recipe v1 (`60` ep, `wd=1e-4`, Mixup `0.2`, LS `0.10`) against Recipe v2.1 (`80` ep, `wd=3e-3` excluding bias/BN, `5`-ep warmup, `5`-ep cooldown, `BN=0.90`, EMA + BN refresh) with **final raw epoch accuracy** as the common primary metric. **Kept Recipe v1 (`60` ep) as the architecture-screening baseline** under our pre-registered decision rule (`+0.04 pp` mean final raw gain, `1/3` seeds improved, `+39.7%` longer training time), while noting v2.1's `~3.7×` tighter seed-to-seed SD (`0.13` vs `0.48 pp`). Also established the back-to-back true end-to-end `predict_fn` L4 GPU timing baseline.
- **Verified 3-seed validation results (`n = 4,500`, `test_idx` untouched):**
  - **Recipe v1 (`60` ep, mean `147.84 s`):** final raw `85.15% ± 0.48 pp` (`85.47%`, `85.38%`, `84.60%`); final-5 mean `85.18% ± 0.47 pp`; best raw `85.35% ± 0.50 pp` (`85.69%`, `85.58%`, `84.78%`).
  - **Recipe v2.1 (`80` ep, mean `206.49 s`):** final raw `85.19% ± 0.13 pp` (`85.24%`, `85.29%`, `85.04%`); final-5 mean `85.24% ± 0.16 pp`; best raw `85.39% ± 0.07 pp`; saved EMA refreshed `85.27% ± 0.12 pp` (`85.31%`, `85.36%`, `85.13%`).
  - **Paired deltas (`v2.1 − v1`, final raw):** `−0.22 pp` (seed `42`), `−0.09 pp` (seed `17`), `+0.44 pp` (seed `29`); mean `+0.04 pp`.
- **Verified back-to-back true end-to-end `predict_fn` L4 GPU latency (same session, all batch transfers + `argmax` + string decode):**
  - `M0_lr2e3` (`79,329` params): `N = 1`: `1.50 ms (0.06)`, `N = 1,024`: `15.52 ms (0.60)` (`65,987 imgs/s`)
  - `M2a_coord5` (`80,409` params): `N = 1`: `1.52 ms (0.07)`, `N = 1,024`: `15.89 ms (0.36)` (`64,434 imgs/s`)
  - `M3a_decomp2` (`80,843` params): `N = 1`: `1.66 ms (0.18)`, `N = 1,024`: `16.75 ms (0.64)` (`61,150 imgs/s`)
- **Diagnostic takeaway:** Confirms seed-42 single-seed differences below `~0.5 pp` are within seed noise, validates v1 as the fast screening reference, and provides an unbiased end-to-end L4 latency baseline showing `FreqCoords2D` costs only `+2.4%` batched latency while `LogDecompress2D` costs `+5.4%`. Ready for Step 2: compact `~4.8k`-parameter `17×17` `irfft2d(ifftshift(D₆(S)²))` spatial-lag branch vs. equal-parameter `17×17` spectral-power-crop control under Recipe v1.
- **Evidence:** [Section 7.9 of the exploration notebook](project1_explorations.ipynb), [3-seed comparison figure](artifacts/experiments/stage3_recipe_seeds/recipe_v1_vs_v21_seeds.png), [3-seed summary JSON](artifacts/experiments/stage3_recipe_seeds/recipe_seeds_summary.json), [Back-to-back E2E L4 timing](artifacts/experiments/stage3_recipe_seeds/e2e_l4_timing_back_to_back.json).
- **Assistance to disclose:** AI-assisted multi-seed experiment & E2E timing design (`gpt-6.2-astra` plan), Colab L4 execution, delegated monitoring (`gpt-6.2-sol`), and notebook/log updates.

## 2026-11-25 · Stage 3b (Step 2): Compact `17×17` Spatial-Lag branch vs. equal-parameter Power-Crop control (rejected)

- **Decision:** Executed Step 2 of the Astra 6.2 plan across all three seeds (`42, 17, 29`) under `60`-epoch Recipe v1 on Colab NVIDIA L4, comparing `M3b_lag17` (`85,401` trainable params; `SpatialLag17` computing zero-lag-normalized `17×17` `irfft2d(ifftshift(D₆(S)²))` verified against complex `ifft2` to `4.77e-7` on GPU) against an identical `+4,992`-parameter control `M3b_power17_ctrl` (`85,401` params; central `17×17` crop of `D₆(S)²` without `irfft2d`) and the 3-seed `M2a_coord5` v1 baseline (`80,409` params). **Rejected both auxiliary branches and retained `M2a_coord5` (`80,409` params)** as reference.
- **Verified 3-seed validation & back-to-back E2E L4 GPU timing results (`n = 4,500`, `test_idx` untouched):**
  - **`M2a_coord5_v1` (`80,409` params, retained):** final raw `85.16% ± 0.48 pp` (`85.47, 85.40, 84.60%`), best raw `85.35% ± 0.50 pp`, hard loss `0.5416`, E2E L4 `N = 1`: **`1.49 ms (0.06)`**, `N = 1,024`: **`15.20 ms (0.30)` (`67,378 imgs/s`)**.
  - `M3b_power17_ctrl` (`85,401` params): final raw `85.38% ± 0.39 pp` (`85.71, 84.96, 85.47%`), best raw `85.46% ± 0.40 pp`, hard loss `0.5298`, pooled 3-seed bootstrap vs base `+0.11 pp [−0.28, +0.50]` (`378` fixed / `363` broken = `+15` net), E2E L4 `N = 1`: `1.93 ms (0.07)` (`+29.6%`), `N = 1,024`: `17.47 ms (0.60)` (`+15.0%`, `58,609 imgs/s`).
  - `M3b_lag17` (`85,401` params): final raw `84.98% ± 0.11 pp` (`84.87, 84.98, 85.09%`), best raw `85.19% ± 0.07 pp`, hard loss `0.5401`, pooled 3-seed bootstrap vs base `−0.16 pp [−0.58, +0.27]` (`381` fixed / `402` broken = `−21` net; `b +39`, `c −24`, `f −17`, `k −15`) and vs power crop `−0.27 pp [−0.67, +0.13]` (`−36` net), E2E L4 `N = 1`: `2.12 ms (0.06)` (`+42.8%`), `N = 1,024`: `18.91 ms (0.46)` (`+24.4%`, `54,162 imgs/s`).
  - All three seed-42 `.keras` checkpoints passed exact save/reload prediction verification on all `4,500` validation images.
- **Diagnostic takeaway:** Clean 3-seed falsification of the fixed `D₆(S)²` inverse-FFT branch: `M3b_lag17` helped class `b` (`+39`) yet hurt `c, f, k, a`, trailed its equal-parameter spectral-power-crop control by `0.40 pp` final raw, and paid a `+24.4%` batched / `+42.8%` single-image L4 latency penalty; `M3b_power17_ctrl`'s modest `+0.11 pp` best-checkpoint lift did not clear zero in the `2,000`-resample group bootstrap (`[−0.28, +0.50]`) and added `+15%–30%` latency. Ready for **Step 3** of the Astra 6.2 plan: isolating global `32×32` receptive-field context directly inside the main spectral branch via a single residual `3×3` depthwise conv at `8×8×96` (`+864` kernel weights) before considering wider residual scaling (`170k`).
- **Evidence:** [Section 7.10 of the exploration notebook](project1_explorations.ipynb), [Stage 3b comparison figure](artifacts/experiments/stage3b_lag/stage3b_lag_comparison.png), [Stage 3b summary JSON](artifacts/experiments/stage3b_lag/stage3b_lag_summary.json).
- **Assistance to disclose:** AI-assisted `SpatialLag17` / `PowerCrop17` design (`gpt-6.2-astra` plan), Colab L4 execution, delegated monitoring (`gpt-6.2-sol`), figure polish, and notebook/log updates.

## 2026-11-25 · Stage 3c (Step 3): Residual `3×3` depthwise `32×32` RF isolation (`M3c_res_dw32`, seed `42`, rejected)

- **Decision:** Executed Step 3 of the Astra 6.2 plan on seed `42` under `60`-epoch Recipe v1 on Colab NVIDIA L4, inserting a single residual `3×3` `DepthwiseConv2D + BN` block at `8×8×96` (`M3c_res_dw32`, `81,465` trainable params = `+1,056` weights) to expand pre-GAP receptive field from `24×24` to `32×32` at fixed filter widths (`24, 48, 96`). **Rejected `M3c_res_dw32` and retained `M2a_coord5` (`80,409` params)** as the compact baseline.
- **Verified seed-`42` validation & back-to-back E2E L4 GPU timing results (`n = 4,500`, `test_idx` untouched):**
  - **`M2a_coord5` (`80,409` params, RF `24×24`, retained):** final raw `85.47%`, final-5 mean `85.50%`, best raw `85.69%` (ep `55`), hard loss `0.5337`, clean train `96.71%`, E2E L4 `N = 1`: `1.51 ms (0.12)`, `N = 1,024`: `15.53 ms (0.47)` (`65,934 imgs/s`).
  - `M3c_res_dw32` (`81,465` params, RF `32×32`): final raw `85.13%` (`−0.33 pp`), final-5 mean `85.21%`, best raw `85.36%` (ep `52`), hard loss `0.5400`, clean train `95.75%`, E2E L4 `N = 1`: `1.63 ms (0.10)` (`+7.6%`), `N = 1,024`: `16.20 ms (0.37)` (`+4.3%`, `63,220 imgs/s`), `153.7 s`.
  - **Paired vs. `M2a_coord5` (best checkpoints):** `106` fixed / `121` broken (`−15` net; exact two-sided McNemar `p = 0.353`; `2,000`-resample paired group bootstrap `−0.33 pp [−1.00, +0.36]`; `h +10, d +3` offset by `b −9, c −7, k −6`, `f 0`). Both `.keras` checkpoints passed exact reload prediction verification.
- **Diagnostic takeaway:** Completing all three steps of the Astra 6.2 plan confirms that every low-parameter variation around the `24-48-96` (`~80k`-parameter) 5-layer plain CNN plateaus tightly at `85.0%–85.7%` (receptive field alone at fixed width does not break the ceiling). Next step: controlled capacity & residual backbone scaling probe on seed `42` to measure the dataset's true accuracy ceiling and map the Accuracy–Params–Latency Pareto frontier.
- **Evidence:** [Section 7.11 of the exploration notebook](project1_explorations.ipynb), [Stage 3c figure](artifacts/experiments/stage3c_rf32/stage3c_rf32_curves.png), [Stage 3c summary JSON](artifacts/experiments/stage3c_rf32/stage3c_rf32_summary.json).
- **Assistance to disclose:** AI-assisted `M3c_res_dw32` design (`gpt-6.2-astra` plan), Colab L4 execution, delegated monitoring (`gpt-6.2-sol`), and notebook/log updates.

## 2026-11-25 · Stage 4a (Accuracy-Ceiling Probe): `~2.8M`-param ResNet-SE (`M4a_res18_se` & `M4b_highres_se`, seed `42`)

- **Decision:** Pivoted temporarily to pure accuracy-ceiling discovery (deferring efficiency optimization until the achievable accuracy ceiling is known). Evaluated two `~2.8M`-parameter (`35×` larger) Residual Squeeze-and-Excitation CNNs with anti-aliased `AvgPool + 1×1` shortcuts and `FreqCoords2D` on seed `42` (`100` epochs, `5`-ep warmup, `lr=1.5e-3`, `AdamW(wd=1e-2)` excluding bias/BN, `Mixup 0.3`, `ε=0.10`, `Dropout 0.3`): 4-stage `M4a_res18_se` (`32→16→8→4`, `2,843,337` params) and high-res 3-stage `M4b_highres_se` (`32→16→8`, `2,823,161` params). **Neither broke past the `~85.7%` single-model CNN ceiling (`+0.00` to `+0.09 pp`, `p ≥ 0.85`).**
- **Verified seed-`42` validation & back-to-back E2E L4 GPU timing results (`n = 4,500`, `test_idx` untouched):**
  - `M2a_coord5` (`80,409` params, ref): final raw `85.47%`, best raw `85.69%` (ep `55`), hard loss `0.5337`, clean train `96.71%`, E2E L4 `N = 1`: `1.54 ms (0.07)`, `N = 1,024`: `15.35 ms (0.47)` (`66,712 imgs/s`).
  - `M4a_res18_se` (`2,843,337` params, `32→16→8→4`): final raw `85.53%`, best raw `85.69%` (ep `96`), hard loss `0.5861`, clean train `100.00%`, paired vs `M2a`: `119/119 (0 net, p = 1.000, CI [−0.64, +0.67])`, E2E L4 `N = 1`: `4.43 ms`, `N = 1,024`: `53.31 ms` (`19,207 imgs/s`), `852.9 s`.
  - `M4b_highres_se` (`2,823,161` params, `32→16→8`): final raw `85.60%`, best raw `85.78%` (ep `55`), hard loss `0.5874`, clean train `99.99%`, paired vs `M2a`: `128/124 (+4 net, p = 0.850, CI [−0.60, +0.80])`, E2E L4 `N = 1`: `3.57 ms`, `N = 1,024`: `97.40 ms` (`10,513 imgs/s`), `1,276.4 s`.
  - **Ensemble / error-overlap check (local, saved seed-`42` predictions):** Majority vote of 3 diverse CNNs (`M4a + M4b + M3b_power17`) reaches **`86.49%`**, and 5-model vote (`M4a + M4b + pow + lag + dw32`) reaches **`86.69%`** (`+1.00 pp` over `M2a`), with only `397 / 4,500` (`8.82%`) missed by all 5 models (`91.18%` solved by `≥1` model).
  - All three checkpoints passed exact reload verification. (Large `33 MB` `.keras` ceiling-probe weights kept locally in `work/` rather than committed to git.)
- **Diagnostic takeaway:** Scaling plain/residual GAP CNN capacity by `35×` yielded zero single-model gain (`99.99%–100.0%` clean train accuracy at restored best checkpoints [epochs `55` and `96`] after smoothed val loss bottomed at epoch `25` [`0.819`]), whereas ensembling diverse models immediately added `+1.00 pp` (`86.69%`, with `133` ties in hard voting). This motivates two complementary checks recommended by `gpt-6.2-astra`: (1) scoring equal-weight **probability averaging** across the saved checkpoints and isolating **mild endpoint-preserving intensity augmentation** (gamma `0.952–1.05` + mirrored `x(1−x)` noise `σ = 0.05`, verified on `train_idx` while ruling out destructive `±5–10°` rotations, `±10%` zooms, and ring erasure) on `M4b_highres_se` (**Stage 4c**); and (2) adding a position-explicit **`514`-bin Residual MLP** branch in parallel with `M2a_coord5` (**Stage 4b**).
- **Evidence:** [Section 7.12 of the exploration notebook](project1_explorations.ipynb), [Stage 4a figure](artifacts/experiments/stage4a_ceiling/stage4a_ceiling_curves.png), [Stage 4a summary JSON](artifacts/experiments/stage4a_ceiling/stage4a_ceiling_summary.json).
- **Assistance to disclose:** AI-assisted ResNet-SE ceiling probe design, Colab L4 execution, delegated monitoring (`gpt-6.2-sol`), critical analysis & `train_idx` perturbation audit (`gpt-6.2-astra`), figure polish, and notebook/log updates.

## Template for future entries

For each dated decision, record:

- Architectural or modelling decision
- Rationale and alternatives considered
- Supporting evidence linked from the exploration notebook
- Sources to cite and assistance to disclose
