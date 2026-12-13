# W32 Fourier-spectrum experiments

**GOAL NOT ACHIEVED.** The selected configuration `polar_power` reached **87.6741%** mean whole-validation accuracy with **165,673 trainable parameters**. On seeds 42, 17 and 29 it classified 3,951, 3,936 and 3,949 of the same 4,500 spectra correctly. The 88% target requires at least 11,880 correct seed–image predictions in total. The measured total was 11,836.

## 1. Measured outcome

| Three-seed mean | W32 | Prune48 + LDA | Folded W48 | Archived W48 |
|---|---:|---:|---:|---:|
| Trainable parameters | 165,673 | 192,617 | 318,473 | 318,953 |
| Ordinary errors / 4,054 | 165.33 | 186.33 | 189.00 | 189.00 |
| Ordinary accuracy (%) | 95.9217 | 95.4037 | 95.3379 | 95.3379 |
| Whole-set errors / 4,500 | 554.67 | 580.00 | 583.00 | 583.00 |
| Streak accuracy (%) | 12.71 | 11.73 | 11.66 | 11.66 |
| Overall accuracy (%) | 87.6741 | 87.1111 | 87.0444 | 87.0444 |
| Ordinary train–validation gap (pp) | 2.87 | 4.49 | 4.56 | 4.56 |
| Ordinary raw NLL | 0.142369 | 0.477423 | 0.255910 | 0.255942 |
| Ordinary calibrated NLL | 0.131025 | 0.175677 | 0.191047 | 0.191042 |
| Overall raw NLL | 0.345972 | 0.657026 | 0.499464 | 0.499481 |
| Overall calibrated NLL | 0.335774 | 0.420700 | 0.469604 | 0.469593 |
| One image (ms) | 1.4932 | 1.5734 | 1.5532 | 1.7781 |
| 1,024 images (ms) | 18.265 | 25.849 | 26.429 | 26.874 |

The ordinary training–validation gap averaged 2.87 percentage points. Raw / calibrated negative log likelihood was 0.1424 / 0.1310 on ordinary spectra and 0.3460 / 0.3358 overall. Lower values indicate more probability assigned to the true label. Calibration uses the archived five-fold validation scoring protocol. The model exported for inference uses raw scores.

The [seed-level comparison and uncertainty analysis](comparison.md) gives matched errors, training times, interleaved latency, both notebook paths, exact McNemar tests and group bootstrap intervals. The frozen validation set guided model development, so the intervals describe this sample and omit model-selection uncertainty. The private test partition and the instructor evaluation remain untouched.

## 2. What the physics measurements support

The Fourier magnitude describes how strongly each spatial frequency and direction appears. A streak concentrates most of this energy along a narrow line. The 37 training-fitted streak probes tested the line itself, its surroundings, a filled-in image, and the central region. The best yielded 56/446. Its unadjusted permutation p-value was 0.196 and its family-adjusted value was 0.980. These measurements leave the amount of residual class information unresolved. If 50 streak labels are correct, 144 ordinary errors are compatible with 88% overall. [Streak tests and pairwise error audit](forensics.md)

Source autocorrelation measures how strongly a pattern overlaps a shifted copy of itself. In ordinary validation images, shifting six pixels vertically gave mean normalized overlap of 0.449 for f and 0.521 for k. For a four-pixel diagonal shift the means were 0.404 for f versus 0.260 for g, and 0.382 for c versus 0.306 for e. The training subset selected both offsets and gave the same directions. The distributions overlap enough that applying a pairwise nearest-neighbour classifier wholesale introduced new errors. [Physical measurements on training and validation](pair_signatures.md)

Centering an angular image on the zero-frequency pixel turns direction and radius into two separate coordinates. A half turn covers every independent direction because the magnitude repeats after 180°. The native 24-pixel crop and a logarithmically spaced polar chart produced complementary predictions. An equal average of their seed-42 scores reached 3,964/4,500 (88.0889%), with 150 ordinary errors and 60 correct streak labels. The teachers together have 330,194 trainable parameters. This observation rules out a universal below-88% ceiling on this validation set. [Teacher score record](teacher_ensemble.json)

## 3. Training and deployment

The exact input transformation, layer widths, training objective, augmentation strengths and learning-rate schedule are embedded in the seed-matched three-cell notebook linked below. The [screening report](screening.md) identifies the input and training design of each measured configuration.

The 32-filter model reads a chart of 20 radii and 32 angles. Its training images come from small deformations of plausible sources and from mixing pairs of decompressed, squared Fourier magnitudes. This lets the classifier learn from gradual changes in directional energy. The saved model samples the chart directly from one spectrum and requires only one network evaluation. [Layer inventory and training recipe](architecture.md)

The specification’s example ID `s1234567` is used for the research bundles. Each folder contains a matched checkpoint and notebook. The validation-only instructor-format file was present for Cell 3. The fresh Cell 2 process blocked reads of the student dataset. [Seed 42](seed_42/s1234567_project1_reduced_notebook.ipynb) · [Seed 17](seed_17/s1234567_project1_reduced_notebook.ipynb) · [Seed 29](seed_29/s1234567_project1_reduced_notebook.ipynb) · [SHA-256 digests](bundle_sha256.json)

## 4. Evidence and provenance

The [screening report](screening.md) records single-seed results. The [raw comparison records](comparison.json) retain unrounded evaluation metrics and paired intervals. Model and feature fitting used the training partition on NVIDIA L4. Validation-only output comparisons and descriptive summaries were computed from saved arrays. The experiment used the project’s frozen split, archived W48 checkpoints and Prune48 comparison outputs. The reconstruction procedure draws on [Fienup (1982)](https://doi.org/10.1364/AO.21.002758). AI assistance contributed to implementation, evaluation and report drafting.

The acceptance checks that remained unmet were overall accuracy. A finite set of training experiments cannot establish a Bayes ceiling.

All 4,500 validation spectra have distinct float32 pixel values, including all 446 streak spectra. Exact duplicate inputs with conflicting labels therefore force zero errors on this sample. Testing exact equality cannot detect ambiguity between different images generated by different classes. [Exact input counts](exact_collisions.json)

Averaging the three seeds’ class probabilities gave 3,958/4,500 correct (87.9556%) with 157 ordinary errors and 61 correct streak labels. The three networks together use 497,019 trainable parameters. All three seeds misclassified 120 of the same ordinary images. [Ensemble diagnostic](seed_ensemble.json)

The highest observed equal-weight three-seed ensemble, `polar_inverse`, classified 3,967/4,500 correctly (88.1556%) and contains 497,019 trainable parameters. The comparison uses complete score vectors from every verified three-seed recipe. [All three-seed ensemble results](seed_ensembles.json)

The W32 also beat the Softplus-calibrated W48 control on both subsets using its raw probabilities. Its raw ordinary and overall NLL were lower than that control’s calibrated 0.178338 and 0.427814, respectively.

The [three-seed leaderboard](three_seed_leaderboard.json) retains all complete recipes and identifies the highest observed mean as well as the model selected under the size, validation, reproducibility and latency requirements.

The highest whole-set mean was 87.7333% for `attention_refined`. The shipped bundle follows the stated multi-metric selection rule. [Accuracy leader and matched controls](verified/attention_refined/comparison.md)

The [checkpoint layer inventory](architecture.md) records the saved graph, shared weights, feature dimensions and the source of its parameter count. The [compiler comparison](compiled_latency.md) records matched optimized timing and prediction parity.

The teacher-guided loss uses softened class probabilities in the tradition of model distillation. Pooling several learned distributions over feature positions is related to structured attention pooling. Here the positions are radial and angular cells in the Fourier chart. [Hinton, Vinyals and Dean (2015)](https://arxiv.org/abs/1503.02531) · [Lin et al. (2017)](https://arxiv.org/abs/1703.03130)

Float32 refers to the Keras policy, model weights and input dtype. Candidate and controls used the same TensorFlow GPU precision settings. TensorFlow’s default permits TensorFloat-32 arithmetic inside supported float32 convolutions and matrix multiplications. [TensorFlow precision settings](https://www.tensorflow.org/api_docs/python/tf/config/experimental/enable_tensor_float_32_execution)

The eight-region polar pooling readout also reached 3,966/4,500 (88.1333%) as a single 189,161-parameter seed-42 model. It made 153 ordinary errors and predicted 65 streak labels correctly. The [post-screening streak analysis](streak_followup.md) quantifies how often a count this large occurs across the recorded predictors under permuted labels.

The [hard-pair comparison](error_pairs.md) counts correct recoveries and newly introduced swaps on each seed. The [training-image pooling maps](attention_maps.md) show how the seed-42 attention model allocated weight across five radial and eight angular positions.

The experiment L4 was terminated and the CLI inventory was checked after termination. [Session closure](session_closed.json)
