# Can a streak predict its assigned class?

**We found a weak training-only lead in the linear-amplitude residual. We did not establish a generalizable nine-class signal above the 0.85 cutoff.** The most interesting result appeared after subtracting the two strongest separable patterns from the decompressed spectrum. Among 1,838 images with verified inverse scales, the nearest residual shared the assigned label 253 times (13.76%). Across 72 label-blind neighborhood comparisons, the adjusted permutation p-value was 0.0681 (unadjusted 0.0015). In a follow-up using only neighbors from the other four folds, the rule scored 248/1,838 (13.49%). These analyses reuse the same examples. Their agreement merits recording the hypothesis, but cannot establish replication.

The single classifier specified before validation scored 48/442 (10.86%, 95% interval 8.29–14.10%) against 11.11% uniform chance. That interval applies to the specified raw-spectrum classifier. The residual result has no independent confirmation. None of the 39 full-population models established a benefit after adjustment. A finite search cannot prove that the source labels were assigned randomly or set a universal ceiling for future classifiers.

**Model decision.** Keep the main model and current training cutoff. Preserve ordinary class supervision through the 0.80–0.825 band, where recognizable digits remain. We found insufficient evidence to deploy a streak branch, change the cutoff to 0.825, or claim an accuracy gain from a new weighting rule. The residual neighbor rule needs a fresh labeled cohort, a frozen inverse, and an end-to-end comparison that includes reconstruction failures. Its current memory cost includes a bank of training residuals.

## 1. Population and measurement

The streak score measures how tightly the spectral energy outside the centre aligns along a single axis. We reproduced the project score on the training and validation memberships. The fixed 0.85 cutoff gives 2,080 training and 442 validation images. The training 90th percentile (0.84619) includes four additional validation images. The project uses the same validation cohort in previous experiments, so our held-out test provides internal confirmation only.

We used the memory-mapped copies of the supplied arrays. We read the training and validation membership keys and indexed the existing group map only at permitted rows. For training, we joined existing groups and pairs within 0.003 root-mean-square (RMS) difference per spectrum pixel. This produced 2,074 groups, including two pairs and two triples. All five stratified folds kept these groups intact. No evaluation image met the exclusion rule for a training link. All 446 validation groups were singletons. The investigation used no test membership.

## 2. What the source images establish

We checked every cached training-streak reconstruction by rounding it to 8-bit pixels, recomputing the Fourier amplitude, taking its log after adding one, and scaling the result to the unit interval. For 1,838/2,080 images, the maximum difference across all 1,024 measured pixels fell below 1e-7. These images admit an 8-bit physical explanation to storage precision. The other 242 have approximate reconstructions. Fourier amplitude discards phase, so several source arrangements, including translations and 180° rotations, can produce the same spectrum. The original handwritten digit and the process assigning the nine labels are unobserved.

![Verified sources for all nine labels](sources.png)

Seven reproducibly sampled verified images per label show the same family of straight and gently bent strokes. A hook, thickness variation, or slant occurs under several labels. Most verified sources (1,760/1,838) have a minor-to-major spatial variance ratio below 0.05, meaning the ink spreads much less across the stroke than along it. Counts by class and ratio are in the metrics file. Label composition is measurable here. True digit purity would require independently annotated source digits.

![Every broad verified exception](exceptions.png)

All 12 verified sources with a variance ratio of at least 0.075 appear above. Several contain detached marks that increase the ratio despite a long central stroke. ID 18749 contains a conspicuous attached side stroke. Its appearance illustrates why a universal digit-1 claim is too strong. A five-fold classifier using detached-ink mass, main-component and fragment moments, and fitted-line errors reached 258/2,080 (12.40%).

![Sources across score bands](bands.png)

Each row samples one band (0.75–0.85, 0.85–0.90, 0.90–0.95 and 0.95–1). Labels and rounded scores appear above the images. Reconstructions in this panel include approximate solutions. Loops and multi-stroke shapes appear in the transition band.

### 2.1. Removing the dominant stroke

For each recovered source we computed the minimum and range of its log amplitude. Both matter because min–max normalization removes the floor as well as the scale. We inverted the observed spectrum with these two parameters. They have a round-trip check on the verified subset. We removed ranks one through three by singular value decomposition in linear amplitude, repeated rank two in squared amplitude (power), and separately fitted a straight spatial centreline with constant Gaussian width and a measured row-by-row ink profile. We tested its signed source residual and its amplitude difference. Fourier magnitudes do not add linearly when sources overlap. A residual can expose a classifier cue without uniquely identifying a hidden digit.

![Raw spectra, source images and linear residuals](residual.png)

The closest cross-label pair in raw spectrum space consists of IDs 3180 and 7518, labeled c and d. Their RMS difference is 0.05572, versus a median nearest-neighbor distance of 0.07869. The best cross-label source-space pair has RMS 0.02892 after allowing a 180° rotation. We found zero exact conflicting pairs in either representation. The residual colour scale is symmetric about zero and set separately per row. Similar inputs with different labels are evidence of difficulty. Without exact collisions or a justified noise model they cannot prove a Bayes error floor.

### 2.2. Quantization, source geometry and ordering

The following percentiles cover the verified sources. Ink mass uses intensities on the 0–1 scale. Nyquist-row amplitude measures energy magnitude at the highest sampled vertical frequency. The radial slope summarizes how quickly amplitude falls with distance from the centre.

| Quantity | 5th percentile | Median | 95th percentile |
|---|---:|---:|---:|
| mass | 36.82 | 55.97 | 81.01 |
| min nonzero | 0.003922 | 0.01961 | 0.1961 |
| zeros | 1 | 1 | 2 |
| distinct values | 514 | 515 | 515 |
| nyquist row mean | 0.4235 | 0.8402 | 1.28 |
| radial slope | -1.457 | -1.354 | -1.137 |
| log range | 3.592 | 3.993 | 4.36 |
| log floor | 0.007813 | 0.04442 | 0.1007 |

Across 41 varying forensic descriptors, the smallest Kruskal–Wallis p-value was 0.181. Across 176 varying morphology descriptors it was 0.00372, above a Bonferroni threshold of 0.05/217. The metrics file includes ANOVA, rank-test and binned mutual-information results. The geometry features cover axial direction, width, length, higher moments, longitudinal ink distribution, binned projections and intensity histograms. These are exploratory whole-training summaries. The prediction tests used held-out folds.

Training counts in a, b, c, d, e, f, g, h, k order were 238, 217, 245, 244, 208, 252, 206, 225 and 245 (equal-count chi-square p=0.229). Class against ten equal-width original index intervals gave p=0.234. These diagnostics test global balance and coarse index dependence. Dataset position never entered a classifier.

## 3. Where coherent spectra still carry class information

Below 0.85 we used archived four-fold out-of-fold predictions from the source and polar teachers, averaged with equal weight. Above 0.85 we examined the full training teachers. Those teachers saw these images with uniform targets, which encourages nearly uniform predictions. The two parts of the curve have different training histories. The 39 independent five-fold streak-only comparisons below address this limitation.

![Teacher accuracy and label entropy by coherence](boundary.png)

| Score interval | Images | Correct | Accuracy | Majority-label share | Relative class entropy |
|---|---:|---:|---:|---:|---:|
| 0.000–0.750 | 18497 | 18057 | 97.62% | 11.80% | 1.000 |
| 0.750–0.800 | 226 | 155 | 68.58% | 43.81% | 0.801 |
| 0.800–0.825 | 75 | 29 | 38.67% | 37.33% | 0.881 |
| 0.825–0.850 | 122 | 15 | 12.30% | 15.57% | 0.990 |
| 0.850–0.875 | 245 | 29 | 11.84% | 15.10% | 0.984 |
| 0.875–0.900 | 500 | 59 | 11.80% | 15.00% | 0.994 |
| 0.900–0.925 | 734 | 87 | 11.85% | 12.26% | 0.999 |
| 0.925–0.950 | 537 | 59 | 10.99% | 13.41% | 0.997 |
| 0.950–1.000 | 64 | 12 | 18.75% | 17.19% | 0.967 |

From 0.75 to 0.80 the teachers achieved 68.58% versus a 43.81% within-band majority share. From 0.80 to 0.825 the difference narrowed to 29 correct versus 28 for the most common label. A comparison with uniform chance alone overstates the evidence for image-dependent prediction in the latter band. From 0.825 to 0.85 the teachers got 15/122 correct. The highest-score bin contains only 64 examples. Its apparent uptick needs replication. Entropy measures label balance within a bin and can be high even when images are individually classifiable.

![Narrow sources below the cutoff](narrow_ordinary.png)

Of 105 ordinary training sources with a variance ratio below 0.05, the out-of-fold teachers got 14 correct (13.33%). The examples include bent or hooked strokes and occasional recognizable shapes. Source elongation alone would suppress some genuine digits.

### 3.1. Frozen teacher transfer

| Teacher | Top 1 | Top 2 | Top 3 | Mean correct-label rank | NLL | Nearest embedding matched |
|---|---:|---:|---:|---:|---:|---:|
| source | 239 | 487 | 731 | 4.91 | 2.1967 | 227 |
| cart | 244 | 499 | 728 | 4.90 | 2.1961 | 209 |
| polar | 258 | 493 | 727 | 4.91 | 2.1981 | 210 |

Counts are out of 2,080. Uniform rankings give expected counts of 231, 462 and 693, with mean rank 5. Embedding comparisons excluded the same group. The cross-validated transfer heads below test whether training a classifier on the internal representations helps. Frozen teacher ranks alone are insufficient to establish a generalization gain.

## 4. Five-fold learning experiments

All new fitting ran on a dedicated Google Colab CPU runtime. Each model saw four training folds and predicted the fifth. Each scaler, including the input scale for each CNN, used only its fitting fold. The folds, preprocessing and random seeds are in the scripts. The CNNs used two convolutional layers and eight epochs. Supervised contrastive encoders learned embeddings for six epochs and classified by cosine similarity to the training class means. The polar CNN used radial samples as channels in a one-dimensional angular convolution. The small MLPs reached their fixed 25-iteration budget, and scikit-learn issued convergence warnings. The search evaluates specific capacity and optimization choices.

The table gives pooled out-of-fold accuracy and negative log-likelihood (NLL), for which lower is better. Uniform predictions have expected accuracy 11.11% and NLL 2.19722. The intervals describe held-out rows conditional on these fitted predictions and use group-clustered standard errors. They omit retraining and selection uncertainty. Each fold had 4,999 group-preserving label shuffles, swapping whole equal-sized groups. We report the minimum single-fold p multiplied by five and then by the number of models, capped at one. This conservative screen avoids treating overlapping training folds as independent replications. Stratification conditions on label counts. The separate label-blind graph test provides the primary training-side family test.

| Model and input | Correct / 2,080 | Accuracy [95% interval] | NLL [95% interval] | Across-fold p | Family p |
|---|---:|---|---|---:|---:|
| morphology svm | 260 | 12.50% [11.08%–13.92%] | 4.585 [4.464–4.706] | 0.074 | 1.000 |
| linear res2 svm | 259 | 12.45% [11.03%–13.87%] | 4.576 [4.457–4.695] | 0.097 | 1.000 |
| detached ink | 258 | 12.40% [10.99%–13.82%] | 2.222 [2.211–2.233] | 0.169 | 1.000 |
| power res2 svm | 255 | 12.26% [10.85%–13.67%] | 4.582 [4.464–4.700] | 0.467 | 1.000 |
| fitted line spectrum | 253 | 12.16% [10.76%–13.57%] | 4.667 [4.546–4.787] | 0.090 | 1.000 |
| spatial ridge logit | 253 | 12.16% [10.76%–13.57%] | 2.384 [2.318–2.450] | 0.098 | 1.000 |
| linear res3 ridge logit | 250 | 12.02% [10.62%–13.42%] | 2.313 [2.291–2.335] | 0.532 | 1.000 |
| morphology extra | 250 | 12.02% [10.62%–13.42%] | 2.231 [2.219–2.243] | 0.348 | 1.000 |
| linear res3 svm | 246 | 11.83% [10.44%–13.22%] | 4.627 [4.509–4.745] | 0.265 | 1.000 |
| morphology ridge logit | 246 | 11.83% [10.44%–13.22%] | 2.219 [2.209–2.230] | 0.180 | 1.000 |
| linear res1 svm | 244 | 11.73% [10.35%–13.11%] | 4.617 [4.498–4.735] | 0.280 | 1.000 |
| linear res2 ridge logit | 239 | 11.49% [10.12%–12.86%] | 2.317 [2.294–2.340] | 0.273 | 1.000 |
| morphology mlp | 239 | 11.49% [10.12%–12.86%] | 2.386 [2.351–2.421] | 0.811 | 1.000 |
| raw svm | 238 | 11.44% [10.07%–12.81%] | 4.643 [4.525–4.762] | 0.109 | 1.000 |
| fitted line source | 237 | 11.39% [10.03%–12.76%] | 4.621 [4.502–4.739] | 0.542 | 1.000 |
| spatial contrastive | 236 | 11.35% [9.98%–12.71%] | 2.197 [2.197–2.197] | 0.708 | 1.000 |
| raw ridge logit | 235 | 11.30% [9.94%–12.66%] | 2.344 [2.320–2.367] | 0.553 | 1.000 |
| morphology forest | 233 | 11.20% [9.85%–12.56%] | 2.233 [2.220–2.245] | 0.370 | 1.000 |
| amplitude svm | 232 | 11.15% [9.80%–12.51%] | 4.637 [4.519–4.755] | 0.268 | 1.000 |
| forensic extra | 231 | 11.11% [9.75%–12.46%] | 2.244 [2.231–2.256] | 1.000 | 1.000 |
| forensic forest | 228 | 10.96% [9.62%–12.30%] | 2.247 [2.234–2.261] | 1.000 | 1.000 |
| linear res1 ridge logit | 226 | 10.87% [9.53%–12.20%] | 2.336 [2.313–2.359] | 0.433 | 1.000 |
| morphology boosting | 226 | 10.87% [9.53%–12.20%] | 2.296 [2.278–2.314] | 0.709 | 1.000 |
| polar embedding logit | 225 | 10.82% [9.48%–12.15%] | 2.252 [2.217–2.287] | 1.000 | 1.000 |
| raw contrastive | 224 | 10.77% [9.44%–12.10%] | 2.197 [2.197–2.197] | 0.667 | 1.000 |
| forensic mlp | 222 | 10.67% [9.35%–12.00%] | 2.273 [2.257–2.289] | 1.000 | 1.000 |
| amplitude ridge logit | 219 | 10.53% [9.21%–11.85%] | 2.345 [2.322–2.369] | 0.772 | 1.000 |
| spatial svm | 217 | 10.43% [9.12%–11.75%] | 4.598 [4.480–4.715] | 0.378 | 1.000 |
| power res2 ridge logit | 213 | 10.24% [8.94%–11.54%] | 2.342 [2.316–2.368] | 1.000 | 1.000 |
| forensic svm | 211 | 10.14% [8.85%–11.44%] | 4.719 [4.601–4.838] | 1.000 | 1.000 |
| polar cnn | 210 | 10.10% [8.80%–11.39%] | 2.200 [2.197–2.204] | 0.734 | 1.000 |
| forensic boosting | 209 | 10.05% [8.76%–11.34%] | 2.291 [2.273–2.308] | 1.000 | 1.000 |
| raw cnn | 208 | 10.00% [8.71%–11.29%] | 2.200 [2.197–2.204] | 1.000 | 1.000 |
| source embedding logit | 208 | 10.00% [8.71%–11.29%] | 2.224 [2.212–2.237] | 0.590 | 1.000 |
| linear res2 cnn | 207 | 9.95% [8.67%–11.24%] | 2.201 [2.198–2.204] | 0.591 | 1.000 |
| spatial cnn | 206 | 9.90% [8.62%–11.19%] | 2.200 [2.197–2.203] | 0.931 | 1.000 |
| forensic ridge logit | 197 | 9.47% [8.21%–10.73%] | 2.212 [2.207–2.218] | 1.000 | 1.000 |
| amplitude cnn | 196 | 9.42% [8.17%–10.68%] | 2.201 [2.197–2.204] | 1.000 | 1.000 |
| cart embedding logit | 178 | 8.56% [7.36%–9.76%] | 2.224 [2.212–2.235] | 1.000 | 1.000 |

### 4.1. Testing residual neighborhoods

We fixed image-space distances without labels, formed one- and eight-neighbor graphs for nine views, and tested each on all streaks, verified inverses, the 0.85–0.90 border, and scores of at least 0.92. Neighbors from the same group were excluded. Across 19,999 joint label permutations, we standardized each graph's label-agreement count under its null and compared it with the maximum standardized count across all 72 graphs. The strongest result was the verified rank-two amplitude residual. We increased simulation precision after an initial 1,999-permutation estimate of 0.0505. The final adjusted estimate was 0.0681 (Monte Carlo standard error about 0.0018).

The post-hoc cross-fold residual neighbor test recorded 42/371, 57/370, 53/367, 50/360 and 46/370 correct. Its descriptive pooled interval is 11.93–15.06%; it omits the search that selected this representation. The soft neighbor vote, assigning 0.20 to the neighbor's label and 0.10 to each other label, gave NLL 2.209. Its probabilities offered no improvement over uniform on this metric. The result warrants distinguishing an unresolved weak local association from a validated classifier.

## 5. Locked validation test

| Population | Accuracy | 95% interval | NLL [95% interval] | Permutation p |
|---|---:|---:|---|---:|
| primary | 48/442 (10.86%) | 8.29%–14.10% | 4.626 [4.375–4.877] | 0.57955 |
| sensitivity | 49/446 (10.99%) | 8.41%–14.23% | 4.615 [4.366–4.865] | 0.54070 |

The locked radial-basis SVM used standardized raw spectral bins, C=1, and the default scale-based kernel width. Its softmax converted one-vs-rest decision scores, which include vote ranks, to probabilities. These scores were overconfident and had substantially worse NLL than uniform predictions. Primary top-two and top-three counts were 93 and 153. The accuracy interval is Wilson's interval and the p-value uses 19,999 validation label shuffles. There was one primary endpoint for one candidate. The overlapping 446-image result is a sensitivity check. The raw SVM has a different input and decision rule from the residual neighbor lead. Testing the latter now on these same labels would extend the locked protocol.

## 6. Reproduction and scope

The scripts are under `work/goal_streak_signal/`. Run `prepare.py` from the repository root, split its inputs.npz into ordered chunks, and upload the chunks and features.py to a dedicated Colab CPU session. Run train.py there. Run teachers.py locally for inference and upload teachers.npz, then run transfer.py, stroke.py and residual_followup.py on the same Colab runtime. Download the prediction archives. Locally run audit.py, exceptions.py, graphs.py, summarize.py and report.py. graphs.py uses a C compiler with OpenMP for the permutation count. metrics.json contains all fold counts, intervals, sub-band results, graph tests, and the exact validation outcomes. The Colab session used Python 3.13.18, NumPy 2.4.6, SciPy 1.16.3, scikit-learn 1.6.1, Keras 3.13.2 and TensorFlow 2.21.0.

The data, canonical score, cached physical inverses, archived out-of-fold probabilities and three seed-42 teachers come from this project. The earlier comparison of 37 probes appears in [the prior forensic report](../goal_w32_moonshot/forensics.md). The [source audit and teacher campaign](../goal_88_all3_sub170k/index.md) documents the inverse and checkpoint provenance. Experiment code, analysis and report preparation used AI assistance.

## 7. Score-band results for every model

Cells give top-1 accuracy and NLL. The interval boundaries and sample counts come from the training streaks. metrics.json includes both intervals and the fold permutation results for each cell. The band-level family correction covers 39 models, five bands and five folds.

| Model | 0.850–0.875 (245) | 0.875–0.900 (500) | 0.900–0.925 (734) | 0.925–0.950 (537) | 0.950–1.000 (64) |
|---|---:|---:|---:|---:|---:|
| amplitude cnn | 11.43% / 2.196 | 10.20% / 2.201 | 7.77% / 2.204 | 10.24% / 2.198 | 7.81% / 2.195 |
| amplitude ridge logit | 9.39% / 2.402 | 11.20% / 2.354 | 10.49% / 2.336 | 10.24% / 2.313 | 12.50% / 2.443 |
| amplitude svm | 10.20% / 4.716 | 13.00% / 4.671 | 10.63% / 4.625 | 10.80% / 4.495 | 9.38% / 5.405 |
| cart embedding logit | 10.20% / 2.272 | 9.20% / 2.240 | 8.04% / 2.213 | 8.38% / 2.203 | 4.69% / 2.214 |
| detached ink | 9.39% / 2.234 | 13.20% / 2.229 | 13.49% / 2.220 | 11.17% / 2.214 | 15.62% / 2.209 |
| fitted line source | 11.02% / 4.915 | 11.40% / 4.568 | 12.53% / 4.593 | 9.87% / 4.624 | 12.50% / 4.199 |
| fitted line spectrum | 13.88% / 4.818 | 11.40% / 4.796 | 11.72% / 4.710 | 12.48% / 4.451 | 14.06% / 4.380 |
| forensic boosting | 11.02% / 2.304 | 10.40% / 2.291 | 10.49% / 2.270 | 9.12% / 2.308 | 6.25% / 2.328 |
| forensic extra | 11.43% / 2.237 | 12.40% / 2.244 | 9.54% / 2.238 | 12.10% / 2.250 | 9.38% / 2.287 |
| forensic forest | 11.43% / 2.270 | 12.00% / 2.244 | 11.04% / 2.234 | 10.43% / 2.255 | 4.69% / 2.271 |
| forensic mlp | 7.35% / 2.307 | 10.60% / 2.272 | 11.72% / 2.257 | 11.36% / 2.272 | 6.25% / 2.340 |
| forensic ridge logit | 8.98% / 2.211 | 8.20% / 2.217 | 8.86% / 2.208 | 11.73% / 2.216 | 9.38% / 2.206 |
| forensic svm | 8.57% / 5.055 | 10.60% / 4.872 | 10.35% / 4.557 | 10.24% / 4.631 | 9.38% / 4.833 |
| linear res1 ridge logit | 11.84% / 2.393 | 11.40% / 2.350 | 10.90% / 2.324 | 9.50% / 2.298 | 14.06% / 2.467 |
| linear res1 svm | 10.61% / 4.690 | 13.40% / 4.736 | 11.72% / 4.568 | 10.61% / 4.462 | 12.50% / 5.258 |
| linear res2 cnn | 11.02% / 2.198 | 10.00% / 2.203 | 9.26% / 2.204 | 10.06% / 2.197 | 12.50% / 2.197 |
| linear res2 ridge logit | 11.43% / 2.360 | 12.40% / 2.327 | 10.90% / 2.309 | 11.36% / 2.281 | 12.50% / 2.470 |
| linear res2 svm | 9.39% / 4.753 | 13.60% / 4.667 | 11.72% / 4.545 | 13.41% / 4.359 | 15.62% / 5.369 |
| linear res3 ridge logit | 14.29% / 2.348 | 11.00% / 2.337 | 12.81% / 2.300 | 10.99% / 2.285 | 10.94% / 2.374 |
| linear res3 svm | 9.80% / 4.767 | 11.80% / 4.702 | 11.99% / 4.564 | 11.55% / 4.542 | 20.31% / 4.947 |
| morphology boosting | 8.57% / 2.341 | 8.40% / 2.300 | 13.22% / 2.272 | 11.36% / 2.285 | 7.81% / 2.448 |
| morphology extra | 10.61% / 2.246 | 13.20% / 2.239 | 13.22% / 2.224 | 10.43% / 2.224 | 7.81% / 2.243 |
| morphology forest | 10.20% / 2.239 | 12.00% / 2.238 | 10.90% / 2.226 | 11.73% / 2.235 | 7.81% / 2.221 |
| morphology mlp | 9.80% / 2.512 | 11.40% / 2.427 | 13.22% / 2.322 | 10.06% / 2.367 | 10.94% / 2.491 |
| morphology ridge logit | 11.43% / 2.255 | 10.60% / 2.223 | 12.81% / 2.210 | 11.73% / 2.217 | 12.50% / 2.180 |
| morphology svm | 9.80% / 4.805 | 11.60% / 4.711 | 13.62% / 4.589 | 12.85% / 4.356 | 14.06% / 4.627 |
| polar cnn | 12.24% / 2.199 | 9.80% / 2.201 | 9.40% / 2.202 | 10.24% / 2.199 | 10.94% / 2.195 |
| polar embedding logit | 9.39% / 2.525 | 12.60% / 2.222 | 10.22% / 2.223 | 10.43% / 2.199 | 12.50% / 2.217 |
| power res2 ridge logit | 8.57% / 2.399 | 9.80% / 2.353 | 11.31% / 2.330 | 9.87% / 2.304 | 10.94% / 2.500 |
| power res2 svm | 10.20% / 4.718 | 14.00% / 4.656 | 11.31% / 4.546 | 12.48% / 4.449 | 15.62% / 5.006 |
| raw cnn | 13.06% / 2.195 | 9.80% / 2.200 | 8.17% / 2.205 | 11.55% / 2.198 | 7.81% / 2.194 |
| raw contrastive | 8.98% / 2.197 | 10.60% / 2.197 | 11.72% / 2.197 | 10.43% / 2.197 | 10.94% / 2.197 |
| raw ridge logit | 10.61% / 2.380 | 11.80% / 2.340 | 11.31% / 2.334 | 11.36% / 2.328 | 9.38% / 2.485 |
| raw svm | 13.47% / 4.745 | 11.80% / 4.662 | 11.04% / 4.584 | 10.99% / 4.584 | 9.38% / 5.286 |
| source embedding logit | 13.47% / 2.273 | 9.00% / 2.243 | 10.49% / 2.213 | 8.75% / 2.203 | 9.38% / 2.199 |
| spatial cnn | 12.24% / 2.199 | 10.20% / 2.200 | 8.58% / 2.203 | 10.43% / 2.197 | 9.38% / 2.194 |
| spatial contrastive | 8.98% / 2.198 | 11.20% / 2.197 | 13.08% / 2.197 | 10.43% / 2.197 | 9.38% / 2.198 |
| spatial ridge logit | 10.20% / 2.741 | 11.60% / 2.368 | 12.26% / 2.340 | 14.15% / 2.287 | 6.25% / 2.465 |
| spatial svm | 8.57% / 4.797 | 9.80% / 4.689 | 10.76% / 4.649 | 11.36% / 4.342 | 10.94% / 4.670 |
