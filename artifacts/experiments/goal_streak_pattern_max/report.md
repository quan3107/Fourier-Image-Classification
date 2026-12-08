# Can a streak spectrum predict its assigned label?

**The streak search found a reproducible training-fold neighbour effect and no confirmed label predictor on validation. Use the existing main-model output on streaks.**

The original rank-two residual matched 271/2080 (13.03%) across five training folds when we included every streak and estimated the missing scales from each input. The frozen rule scored **47/442 (10.63%)** on the 442 validation streaks, with NLL **2.20086** versus **2.19722** for uniform probabilities. We also resolved **all 242** previously unverified sources and measured what happened to their faint pixels.

## 1. Population and evaluation

The supplied 32 × 32 images contain Fourier magnitudes. Each pixel measures the strength of a spatial frequency. The streak score measures how tightly the strong frequencies away from the centre align with one axis. We used the established threshold of 0.85 and the same 21,000 training and 4,500 validation memberships as the main models. The primary experiment has 2,080 training streaks and 442 validation streaks. Lowering the gate to the training 90th percentile (0.846189) adds four validation images. The two cohorts overlap.

We retained the earlier five stratified folds. They keep 2,074 groups intact, including two pairs and two triples. The grouping joins the project duplicate map with links at a root-mean-square difference of at most 0.003 per spectrum pixel. We independently checked every validation streak against all 21,000 training images, including the ordinary-image transfer pool. There were zero links. All 446 validation streaks belong to distinct groups. Row IDs identify examples in figures and audit files. Prediction code receives image features and the labels of its training examples.

### 1.1. What counted as confirmation

We wrote the selection and testing rules before the new validation evaluation. Each outer fold supplied predictions for images excluded from that fold's classifier fit. Inner group splits selected training duration, kernel settings and probability shrinkage. For shrinkage, the rule mixes a model's probabilities with a uniform distribution using an inner-fold choice among 0.01, 0.04, 0.12, 0.30, 0.60 and 1.00 for the model weight. The nearest-neighbour lead uses a fixed probability of 0.135 for the neighbour's label. The remaining eight labels divide the remaining probability equally.

We froze the original residual hypothesis, the highest-accuracy candidate, the lowest-loss candidate, and the strongest one-vs-rest class ranking from eligible training-fold predictions. Duplicate multiclass finalists count once. The specialist retains its selected class probability and shares the remainder equally. After freezing the names and code hashes, we generated and hashed all 446 probability vectors for each finalist **before joining any validation labels**. The lock and prediction seal record the order. [Protocol](../../../work/goal_streak_pattern_max/protocol.md) · [Finalist lock](finalists.json) · [Prediction seal](prediction_seal.json)

We tested multiclass accuracy and negative log likelihood (NLL), and the specialist's area under the receiver operating characteristic curve (AUROC), with 99,999 one-sided label permutations. The permutations preserve the validation class counts. Holm's procedure controls the family of primary tests at 0.01. Uniform probabilities give NLL ln(9) = 2.197225 nats per image. A lower value means the classifier gives greater probability to the correct labels on average. The training-frequency predictor controls for guessing from marginal class frequencies. Wilson intervals quantify uncertainty in accuracy. We report the four-image sensitivity extension and paired main-model changes descriptively.

Earlier project experiments used these same validation images. This pass provides a newly locked internal test of the residual lead. Independent replication would require fresh labelled images. We read only training and validation memberships. The instructor evaluation remains separate.

## 2. What produced the rank-two neighbour matches?

We reproduced the earlier calculation using its verified inverse scales. We transformed the logged pixel values back to linear Fourier amplitude and removed the two largest separable row-by-column patterns using singular value decomposition. The remaining signed amplitude is the rank-two residual. We matched each image to its nearest residual in Euclidean distance.

The full verified-only graph reproduced **253/1,838** same-label directed edges (13.76%). The original 72-graph search gave an unadjusted permutation p of 0.0015 and an adjusted p of 0.0681. Excluding neighbours from the query's own fold reproduced **all 1,838 archived neighbour identities** and **248/1,838** matches (13.49%). Our single-image scale estimator recovered the **same 1,838 cross-fold neighbours**, despite having access only to the input spectrum. The missing scale therefore does not explain the training matches. We froze a literal 1,838-reference replay alongside the all-streak model to measure the effect of changing reference-bank membership on validation.

| Query class | Verified images | Full-graph matches | Cross-fold matches | Expected cross-fold matches under shuffling |
|---|---:|---:|---:|---:|
| a | 212 | 29 | 24 | 24.3 |
| b | 194 | 21 | 20 | 20.4 |
| c | 217 | 32 | 31 | 25.9 |
| d | 213 | 39 | 40 | 24.4 |
| e | 183 | 26 | 22 | 18.5 |
| f | 225 | 32 | 31 | 27.5 |
| g | 192 | 26 | 29 | 20.0 |
| h | 188 | 23 | 22 | 18.9 |
| k | 214 | 25 | 29 | 24.5 |

Class d contributed the largest excess, with 40 matches against 24.4 expected. Class g contributed 29 against 20.0. The 248 cross-fold matches contain 86 directed edges from reciprocal pairs. Counting each reciprocal pair once leaves 205 distinct matching links. The group- and fold-preserving shuffle expected 204.4 **directed** matches across all classes. Its p of 0.004 characterises the already-discovered graph on the same training sample.

![Cross-fold spectrum, residual and source pairs](residual_pairs.png)

The examples pair same-label and different-label neighbours at two distance levels. Each signed residual panel uses its own symmetric colour range. The residual retains fine spatial-frequency structure of an individual stroke. Close visual agreement occurs with both label outcomes.

![Frequency contributions and matching counts by class](residual_geometry.png)

The middle two frequency-radius bands, 6–10 and 11–15 bins from the centre, account for about 69% of the squared neighbour distance in both groups. Frequencies within ten degrees of the main ridge contribute about 20% in both. Reciprocal links make up 34.7% of matching and 34.5% of nonmatching edges. We compared distance, neighbour popularity, geometry, angle sectors, radial bands and all 514 distinct frequency locations after collapsing half-turn pairs, using 3,999 group-label shuffles. Across 531 comparisons, the smallest adjusted frequency-bin p was 0.67375. These measurements locate the spectral variation used by the distance and provide no supported localisation of the excess label matches to a particular frequency, stroke subtype or hub. [Every directed pair](residual_pairs.npz)

## 3. Reconstructing the missing scales and pixels

### 3.1. A blind, single-image inverse

Min–max scaling removes the minimum and range of the logged Fourier amplitude. We estimated both by requiring a compact, nonnegative source to have nearly zero overlap with itself at sufficiently large displacements. Integer and quarter-grid constraints on an 8-bit source further narrow the admissible scales. We recovered candidate source pixels with alternating Fourier-magnitude and spatial-support projections, rounded them to 8 bits, and evaluated their maximum error across all 1,024 measured bins. Each image supplies its own fitting target. The method uses no labels, cached inverse scales or row identifiers.

On the original verified cohort, median absolute error was 4.14e-08 in log range and 4.07e-08 in log floor. The fast blind path verified 1,945/2,080 sources. The adaptive blind path restarts on failed round trips, widens the integer search, fits tilted or disconnected spatial support when the overlaps warrant it, and polishes candidate pixels against the measured spectrum. Starting from the spectrum alone, it verified **2,080/2,080** training sources. Its largest absolute measurement error was **1.59e-15**. The identical frozen adaptive inverse verified 446/446 previously unseen sensitivity inputs. All 446 remained eligible for the prediction comparison. We checked individual-image and batched execution on 19 training cases, including difficult inverses. [Preprocessing verification](preprocessing_check.json)

### 3.2. Resolving all 242 earlier failures

The earlier source-generation code applied its integer-scale search and long reconstruction retries only below the streak cutoff. The old streak bank therefore contains first-pass estimates. We found a measurable distinction between pixel preprocessing conventions. Scaling the 8-bit pixels to float32 before taking a double-precision Fourier transform resolves six of the 242 old failures without changing their pixels. A fast blind inversion separately resolves 195. Taking the better round trip covers 196. Repeated phase retrieval and bounded pixel optimisation raise this to 237. The five remaining cases have image-specific physical explanations.

![Old and verified inverses over the original error distribution](reconstruction.png)

The six columns span the minimum through maximum of the original errors. The lower panels use the same error scale, from dark purple at 10⁻¹⁵ or below to yellow at 1. An apparently recognisable stroke can still give incorrect Fourier amplitudes over much of the grid. The two reconstructions can also differ by translation or a half-turn, both of which preserve Fourier magnitude.

![Last five reconstructions, including the detached pixel](difficult_sources.png)

IDs 6227 and 19314 required log ranges of 3.22814 and 3.17955, both below the old integer solver's lower bound of 3.25. A tighter, tilted search window recovered IDs 65 and 8100. ID 7434 contains an isolated pixel with intensity 32/255 beside a 67-pixel main component. Its recovered column-overlap curve vanishes at intermediate shifts and becomes positive again at larger shifts. That pattern revealed the gap and justified allowing a second piece of ink. The isolated pixel sits just above the dim-pixel threshold. All five final forward errors fall below 8 × 10⁻¹⁷.

The 242 original failures have class counts of 26, 23, 28, 31, 25, 27, 14, 37 and 31 in a–h, k order. Their class-by-failure chi-square p is 0.210. We evaluated separate group-fold probes within these 242 examples, with the original cohort fixed for diagnosis. The largest conditional accuracy was 30/242 (12.40%) for failed242 rank2. The six conditional models reached a lowest NLL of 2.19732. Each training fold contains only about 190 members of this cohort before the inner split, so its estimates have substantial uncertainty. The imaging evidence now supplies an 8-bit physical explanation for every former failure.

### 3.3. Faint ink, roundoff and spatial overlap

![Full sources and faint-only pixels for every class](dim_pixels.png)

Among the original 1,838 verified sources, 1,724 contain at least one pixel in the full 1–30/255 interval. The interval contains 14,136 pixels and 0.81% of the recovered ink intensity. Of those pixels, **14,100/14,136 (99.75%)** lie within two pixels of a brighter stroke pixel. Their placement largely follows the stroke boundary. The enlarged brightness scale makes scattered edge pixels visible across all nine labels.

![Every original verified example with distant dim ink](detached_ink.png)

Only 16 of the original verified sources contain dim ink more than two pixels from the bright core. The figure shows all 36 distant pixels in those sources. Extending the count to the independently checked 2,080 physical explanations gives 16,136 dim pixels, of which 46 lie farther than two pixels from the core in 20 images. These small detached marks motivated the synthetic faint-digit controls and the tests of full-minus-bright-core amplitude and autocorrelation.

The corrected forward transform reproduces every measured training bin within 1.59e-15. In the original verified group, 709 spectra agree bit for bit with the reconstructed float32 spectrum using our SciPy calculation. The remaining differences occur at numerical minima. We tested exact zero locations, tiny nonzero values, opposite-bin discrepancies, and the residual against a freshly reconstructed 8-bit source. Fourier magnitude admits equivalent translations, half-turns and, in principle, other sources with the same magnitude. The round trip establishes a physical explanation of the observations. It cannot identify a unique original drawing or its intended digit.

![Autocorrelation and ridge subtraction](autocorrelation.png)

The inverse Fourier transform of squared amplitude gives the exact circular autocorrelation for that amplitude. Each displacement measures the overlap of the source with a translated copy of itself. The off-axis panels suppress the central bar and show the remaining overlap on a shared 0–0.18 scale relative to zero-displacement overlap. Candidate views also included rank 1–8 residuals, angular notches, the exact discrete spectrum of a finite straight bar, a Gaussian straight-bar fit with row-wise intensity, line integrals across angles, radial profiles, and products of displaced autocorrelation values. Those products measure higher-order structure of the overlap image. The original Fourier phases needed for a true source bispectrum are unavailable.

## 4. Training-fold prediction and positive controls

We evaluated 137 model or control configurations in five group-disjoint folds. Of these, 87 image-dependent configurations qualified for finalist selection. We also kept one image-independent class prior, 36 historical-checkpoint configurations, 12 conditional-cohort probes and the fixed historical reference-bank replay. The model-level search is exploratory. The frozen validation comparison addresses the selection effect.

### 4.1. Fitted model families

| Family | Models | Best training-fold accuracy | Lowest training-fold NLL |
|---|---:|---|---|
| Physical views and classical classifiers | 45 | 276/2080 (13.27%) · Rank-five cosine neighbours | 2.19554 · Rank two, all 2,080 references |
| Adaptive residual neighbours | 3 | 275/2080 (13.22%) · residual multiview vote | 2.19648 · residual multiview vote |
| Neural and metric models | 15 | 248/2080 (11.92%) · mlp raw | 2.19659 · cnn wings |
| Independently verified source models | 14 | 271/2080 (13.03%) · Rank two, verified inverse | 2.19554 · Rank two, verified inverse |
| Ordinary and synthetic spectral transfer | 8 | 249/2080 (11.97%) · overlay rank2 | 2.19721 · ordinary wings |
| Synthetic dim-source readers | 3 | 234/2080 (11.25%) · ghost source spectrum | 2.19813 · ghost source spectrum |
| Historical teacher diagnostics | 36 | 268/2080 (12.88%) · teacher cart residual mlp | 2.19643 · teacher cart native tune |
| Original-cohort conditional diagnostics | 12 | See subset-specific rows | Different cohort sizes |
| Literal historical reference-bank replay | 1 | 265/2080 (12.74%) · Rank two, original 1,838 references | 2.19619 · Rank two, original 1,838 references |

The nearest-neighbour variants explored temperature-weighted cosine neighbours, multiple residual ranks, angular alignment, band-restricted distances, and learned reliability for directed neighbour pairs. Kernel ridge and radial-basis support-vector machines selected bandwidth and regularisation on inner training groups. NCA encouraged a same-label stochastic neighbour. Our minibatch LMNN variant pulled a fixed within-class target closer while penalising nearby impostors. Triplet and supervised contrastive objectives used class-labelled examples only inside the training partition.

Residual MLPs used two residual hidden blocks, dropout and AdamW with cosine learning-rate decay. The CNNs used three downsampling stages with residual channel blocks. Cartesian inputs were averaged over each 180° frequency pair. Polar and line-integral inputs used a half-turn angular domain, with circular padding across its boundary. We verified that enforcing exact symmetry before interpolation produces identical standardised training matrices in all five polar folds. The 15 neural and metric configurations had a 112-epoch budget, a minimum of 80 epochs, and an inner-fold checkpoint rule. For calibrated candidates, the inner groups selected the share of the fitted prediction to retain when mixing it with uniform probabilities (1%, 4%, 12%, 30%, 60% or 100%). The original rank-two replay used its pre-specified fixed probabilities.

![Training and inner-fold losses for two residual networks](learning_curves.png)

Across five folds, mlp rank2 selected a median checkpoint at epoch 4 and ended with median training loss 0.175 and inner loss 6.682. The cnn rank2 selected a median checkpoint at epoch 4 and ended with median training loss 1.257 and inner loss 3.126. We report the selected checkpoint and observed training trajectory for each fold. A longer schedule increases the opportunity to fit the supplied labels. Improvement on unseen groups is the test of whether that fit carries class information.

### 4.2. Historical teachers

We used the seed-42 Cartesian, polar and reconstructed-source Keras teachers. For each, we extracted the first two intermediate activation summaries and the final embedding, then fit linear, RBF-SVM, MLP and gradient-boosting probes. A low-learning-rate transfer run also updated the pretrained embedding and logits, final normalisation offsets and a diagonal centre-tap correction in the last convolution. Each teacher ran on its native view and on a ridge-removed input. The source teacher used the absolute spatial bar residual. The spectral teachers used the magnitude of the rank-two residual after log compression.

The original training code supplied uniform targets for streaks, but those teachers had already seen the outer-fold images. We report their 36 group-fold transfer configurations as diagnostics and exclude them from finalist selection. Fresh ordinary-only classifiers supply the inductive transfer comparison. The best diagnostic accuracy was 268/2080 (12.88%) for teacher cart residual mlp. The lowest NLL across these exposed-checkpoint probes was 2.19643. All 30 original ReLU MLP fits reached their 400-iteration limit. We repeated each fit with smooth tanh activations, the same two hidden widths and regularisation, and a larger L-BFGS budget. All 30 smooth fits converged without warnings in 643–1185 iterations.

### 4.3. Does a known faint digit survive the pipeline?

We sampled 6,300 verified ordinary training sources, 700 per class, and removed any group or near-duplicate link to the streak training pool. We used disjoint ordinary groups for reference training (4,724), tuning (788) and positive-control evaluation (788). We generated synthetic spectra by adding a digit at a peak gain between 2 and 30 out of 255 to a procedurally drawn bright bar **in source space**, quantising the combined image, and applying the Fourier encoding. This preserves the interaction between sources. Adding two magnitudes would discard that interaction.

The synthetic and ordinary readers use a nonlinear radial-basis expansion with 512 training landmarks. We evaluated ordinary readers directly on streaks, on re-encoded rank-two residuals and on off-axis overlap. Separate readers trained on synthetic bars with known faint digits. The dim-source reader isolated pixels at 1–30/255 after blind inversion on both synthetic and real inputs.

![Known faint digits and blind source reconstructions](synthetic_examples.png)

These five examples come from the independent ordinary control groups and all pass the real streak gate. The bright bar dominates the measured spectrum. Thresholding the blind source estimate can retain parts of the surrounding digit even when the complete source fails the 8-bit verification criterion.

![Matched positive controls and real streak performance](transfer_controls.png)

| Synthetic-trained input | All 788 synthetic controls | 501 synthetic controls with score ≥0.85 | 2,080 real training streaks |
|---|---:|---:|---:|
| Measured spectrum | 231/788 (29.31%) | 131/501 (26.15%) | 222/2080 (10.67%) |
| Rank-two amplitude residual | 176/788 (22.34%) | 100/501 (19.96%) | 249/2080 (11.97%) |
| Off-axis spatial overlap | 274/788 (34.77%) | 167/501 (33.33%) | 214/2080 (10.29%) |
| Blind dim-source shape | 299/788 (37.94%) | 186/501 (37.13%) | 213/2080 (10.24%) |

The dim-source reader recovered 89/243 (36.63%) controls at gains of 2–10/255 and 100/261 (38.31%) at 20–30/255. The same mapping reached 213/2080 (10.24%) on real training streaks. This pattern supports sensitivity to a deliberately introduced digit while providing little evidence for the same mechanism in these real measurements. Exact 8-bit verification of the fast first-pass inverse succeeded for only 1/6,300 synthetic mixtures. The positive-control classification results therefore measure what the reconstructed inputs actually retained under this harder forward model. The controls probe this particular overlay process and range of faint-digit strengths.

### 4.4. Individual classes and pairwise separation

![One-vs-rest class ranking across eight representations](per_class_auc.png)

AUROC measures how often a randomly selected positive example ranks above a negative one, with half credit for ties. A value of 0.5 corresponds to chance ordering. Binary Brier score measures squared probability error per class. The table reports the best eligible out-of-fold AUROC for each class, selected from the stated search. Searching across many combinations raises the expected maximum even under random labels.

| Class | Model with largest CV AUROC | AUROC | Binary Brier | Binary log loss |
|---|---|---:|---:|---:|
| a | knn bar | 0.5499 | 0.10124 | 0.35517 |
| b | krr forensic | 0.5364 | 0.09347 | 0.33469 |
| c | nca rank2 | 0.5694 | 0.10383 | 0.36204 |
| d | overlay raw | 0.5632 | 0.10353 | 0.36143 |
| e | clean digit on ghost | 0.5537 | 0.09022 | 0.32623 |
| f | svm wings | 0.5457 | 0.10657 | 0.36960 |
| g | ridge / cert rank2 | 0.5596 | 0.08918 | 0.32277 |
| h | svm bar | 0.5531 | 0.09638 | 0.34221 |
| k | svm forensic | 0.5682 | 0.10374 | 0.36165 |

Among the 36 pairwise rankings per eligible model, the largest exploratory AUROC was 0.6170 for b versus d using knn raw. This comparison was selected across the full search. We additionally rebuilt class votes under 9,999 group-preserving permutations for ten label-blind neighbour graphs. The simultaneous two-sided family includes nine one-vs-rest and 36 pairwise hypotheses per graph. The smallest adjusted p was 0.5645 (ab, wings, AUROC 0.5734, unadjusted p 0.0014). The metrics file includes every pairwise ranking and the individual class losses, including the early folds and the unsuccessful models.

![Angle, width, length and curvature by class](class_geometry.png)

The reconstructed angle and width distributions overlap across classes. The fraction of variation explained by class is 0.18%–0.51% across the two circular angle coordinates, width, length and centreline deviation. The smallest adjusted permutation p across these five geometry measures is 0.6585. The source features still capture substantial physical variation among individual strokes.

## 5. Locked internal confirmation

The highest eligible pooled accuracy belonged to Rank-five cosine neighbours and the lowest eligible NLL to Rank two, verified inverse. The original all-streak residual rule remained in the comparison regardless of either ranking. A training-only protocol addendum also fixed the original 1,838-image reference bank before finalist selection or validation access. We applied the same blind spectrum transform to every validation query and varied only which training references could supply its label. The locked multiclass rules and the specialist generated 9 primary hypotheses. Distinct algorithms retain separate tests when their predictions coincide. Before joining labels, we also reconstructed one validation spectrum in isolation and reproduced each locked predictor's nine probabilities. [Single-image probability replay](inference_check.json)

| Candidate | Training CV accuracy | Primary accuracy (95% Wilson interval) | Primary NLL | Adjusted p, accuracy | Adjusted p, NLL |
|---|---:|---:|---:|---:|---:|
| Rank two, all 2,080 references | 271/2080 (13.03%) | 47/442 (10.63%), 8.09%–13.85% | 2.20086 | 1.000 | 1.000 |
| Rank-five cosine neighbours | 276/2080 (13.27%) | 61/442 (13.80%), 10.90%–17.33% | 2.20158 | 0.42336 | 1.000 |
| Rank two, verified inverse | 271/2080 (13.03%) | 47/442 (10.63%), 8.09%–13.85% | 2.20086 | 1.000 | 1.000 |
| Rank two, original 1,838 references | 265/2080 (12.74%) | 53/442 (11.99%), 9.29%–15.35% | 2.19785 | 1.000 | 1.000 |

![Frozen finalists in training folds and on validation](finalists.png)

Keeping the original 1,838 references gave **53/442 (11.99%)** on the primary cohort. Adding the 242 recovered training references changed 56 of 442 class predictions, gained 3 correct labels and lost 9. The corresponding change in streak NLL was +0.00301.

The rank-five rule gave the strongest nine-way validation accuracy, 61/442 (13.80%). Its permutation p rose from 0.04704 to 0.42336 after correction across the nine frozen tests. Its NLL of 2.20158 was worse than the uniform value of 2.19722. The literal original-bank replay had an unadjusted accuracy p of 0.30555. The expanded rank-two bank had an unadjusted p of 0.64027. The independently verified inverse produced the same class predictions and probabilities as the fast inverse on this cohort.

The frozen class-c specialist used nca rank2. Its training AUROC was 0.5694. On the primary cohort it ranked 59 positives against 383 negatives with AUROC **0.4936**, adjusted p **1.000**, binary Brier 0.11648 and binary log loss 0.39732. Its nine-way probability vector gave 51/442 (11.54%), 8.89%–14.85% and NLL 2.19919. The image-independent training prior gave 46/442 (10.41%) and NLL 2.19982.

| Frozen prediction rule | 446-image sensitivity accuracy (95% Wilson interval) | Sensitivity NLL |
|---|---:|---:|
| Rank two, all 2,080 references | 48/446 (10.76%), 8.21%–13.98% | 2.20058 |
| Rank-five cosine neighbours | 61/446 (13.68%), 10.80%–17.18% | 2.20223 |
| Rank two, verified inverse | 48/446 (10.76%), 8.21%–13.98% | 2.20058 |
| Rank two, original 1,838 references | 54/446 (12.11%), 9.40%–15.46% | 2.19759 |
| specialist | 51/446 (11.43%), 8.81%–14.72% | 2.19924 |

On the 446-image sensitivity cohort, the rank-five accuracy p was 0.05508 and its NLL p was 0.17369. The corresponding p-values were both 0.27726 for the original rank-two reference bank and both 0.60519 for the expanded bank. The class-c specialist's AUROC was 0.4926 (p = 0.57151). These sensitivity tests are descriptive. [Validation statistics](confirmation.json)

The sensitivity cohort contains all 442 primary examples, so it supplies no independent replication. The primary accuracy interval for the mandatory rule spans 8.09% to 13.85%. Its mean NLL difference from uniform was +0.00364 nats per image, with a descriptive paired 95% t interval of -0.00277 to +0.01004. Each selected validation spectrum belongs to a distinct group. For scale, an independent-binomial calculation using the first Holm threshold would require 71 correct on 442 images. A rule with true accuracy 13.5% would reach that threshold about 6.84% of the time. The formal tests used the empirical class counts through permutation.

### 5.1. Effect on the existing 4,500-image validation systems

For each frozen rule, we replaced the seed-42 main model probabilities only when the fixed 0.85 gate opened. We used the original saved logits and applied softmax without recalibrating on validation. Gains and losses count the images whose correctness changed. The NLL change is combined minus baseline, so a negative value favours the combined system.

| Main model | Streak rule | Gained / lost | Net correct | Whole validation accuracy | Whole NLL | Change in NLL |
|---|---|---:|---:|---:|---:|---:|
| regional morph guided | Existing head | — | 0 | 3946/4500 (87.69%) | 0.34582 | 0.00000 |
| regional morph guided | Rank two, all 2,080 references | 41 / 44 | -3 | 3943/4500 (87.62%) | 0.34603 | +0.00021 |
| regional morph guided | Rank-five cosine neighbours | 54 / 43 | +11 | 3957/4500 (87.93%) | 0.34611 | +0.00028 |
| regional morph guided | Rank two, verified inverse | 41 / 44 | -3 | 3943/4500 (87.62%) | 0.34603 | +0.00021 |
| regional morph guided | Rank two, original 1,838 references | 46 / 43 | +3 | 3949/4500 (87.76%) | 0.34574 | -0.00008 |
| regional morph guided | specialist | 33 / 32 | +1 | 3947/4500 (87.71%) | 0.34587 | +0.00005 |
| polar power | Existing head | — | 0 | 3951/4500 (87.80%) | 0.34723 | 0.00000 |
| polar power | Rank two, all 2,080 references | 40 / 53 | -13 | 3938/4500 (87.51%) | 0.34753 | +0.00030 |
| polar power | Rank-five cosine neighbours | 52 / 51 | +1 | 3952/4500 (87.82%) | 0.34760 | +0.00037 |
| polar power | Rank two, verified inverse | 40 / 53 | -13 | 3938/4500 (87.51%) | 0.34753 | +0.00030 |
| polar power | Rank two, original 1,838 references | 45 / 52 | -7 | 3944/4500 (87.64%) | 0.34723 | +0.00001 |
| polar power | specialist | 23 / 32 | -9 | 3942/4500 (87.60%) | 0.34736 | +0.00014 |

As a calibration control, assigning exactly uniform probabilities to all primary streaks gives whole-validation NLL of 0.34568 for regional morph guided and 0.34717 for polar power. This control quantifies how much of a loss change can come from reducing confidence without reading an image-dependent label cue.

The rank-five rule added 11 correct predictions to the regional model and one to the polar model across 4,500 images. Both systems assigned slightly less probability to the true labels overall after the replacement. On this split, the uniform gate gave lower NLL than every image-dependent replacement for both main models.

**Architecture decision.** Use the selected main model's existing nine-class head on every spectrum, including streaks. This adds zero parameters and requires no extra reference bank or inverse reconstruction during inference. None of the frozen image-dependent rules met the evidence threshold for deployment. The paired counts quantify the observed gains and losses. Their uncertainty leaves room for a weaker or differently encoded signal.

## 6. Reproducibility and scope

All classifier fitting, including nearest-neighbour reference selection, classical probes, fine-tuning and calibration, ran on the dedicated Google Colab CPU. Local work comprised per-image physical inversion, fixed-graph forensic replay, statistical summarisation and rendering. We used only the project data and the three project teacher checkpoints. The Colab run used Python 3.13.18, numpy 2.4.6, scipy 1.16.3, scikit-learn 1.6.1, tensorflow 2.21.0, keras 3.13.2. Group folds use the archived seed-932 assignment. Inner splits use seeds 117–122. Neural fits use seed 4117 plus the fold index. The synthetic forward model uses seed 733. The confirmation permutation seed is 932117. The metrics preserve each fold's selected hyperparameters, inner learning history where applicable, and class-specific outcomes.

The experiment scripts live in [the research directory](../../../work/goal_streak_pattern_max). The preprocessing, training, freeze and evaluation stages have separate entry points. The discovery snapshot preserves the exact sources used on Colab. [Reproduction sequence](../../../work/goal_streak_pattern_max/reproduce.md) · [Discovery source archive](../../../work/goal_streak_pattern_max/colab_discovery_sources.zip) · [All metrics](metrics.json) · [Out-of-fold probabilities](cv.zip) · [Unlabelled finalist predictions](locked_predictions.npz)

The original graph, duplicate folds, historical reconstruction method and teacher definitions come from the project's earlier studies. We adapted the existing sparse-overlap and Fourier integer-grid inverse, and added disconnected support, numerical forward checks, grouped training, the synthetic positive controls and the locked evaluation. AI assistance contributed to code, analysis and report preparation. [Prior streak experiment](../goal_streak_signal/report.md) · [Teacher and inverse study](../goal_88_all3_sub170k/index.md)

The metric objectives follow published neighbourhood components analysis, large-margin nearest-neighbour learning and supervised contrastive learning, with the minibatch adaptations described above. [Goldberger et al.](https://proceedings.neurips.cc/paper_files/paper/2004/file/42fe880812925e520249e808937738d2-Paper.pdf) · [Weinberger and Saul](https://jmlr.org/papers/v10/weinberger09a.html) · [Khosla et al.](https://proceedings.neurips.cc/paper/2020/hash/d89a66c7c80a29b1bdbab0f2a1a94af8-Abstract.html)

## 7. Complete five-fold results

Each fold cell gives correct / evaluated and NLL in nats. The final columns pool predictions over all five held-out folds. Conditional probes use their indicated subset. Historical teacher rows use group-disjoint probe fitting with the original checkpoint exposure described above.

### 7.1. Physical views and classical classifiers

| Model | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 | Pooled accuracy | Pooled NLL |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| gbdt forensic | 50/416 · 2.19736 | 34/418 · 2.20295 | 39/416 · 2.19743 | 50/415 · 2.19719 | 47/415 · 2.19755 | 220/2080 (10.58%) | 2.19850 |
| gbdt morph | 37/416 · 2.19741 | 44/418 · 2.20509 | 50/416 · 2.19711 | 59/415 · 2.19670 | 40/415 · 2.19733 | 230/2080 (11.06%) | 2.19874 |
| knn amplitude | 42/416 · 2.20436 | 41/418 · 2.19979 | 54/416 · 2.19671 | 38/415 · 2.19840 | 49/415 · 2.19601 | 224/2080 (10.77%) | 2.19906 |
| knn autocorrelation | 50/416 · 2.20105 | 49/418 · 2.20753 | 48/416 · 2.20130 | 35/415 · 2.19723 | 56/415 · 2.19672 | 238/2080 (11.44%) | 2.20078 |
| knn bar | 51/416 · 2.19735 | 52/418 · 2.19793 | 57/416 · 2.19608 | 45/415 · 2.19642 | 37/415 · 2.20040 | 242/2080 (11.63%) | 2.19763 |
| knn bar source | 46/416 · 2.19926 | 46/418 · 2.19753 | 52/416 · 2.19695 | 46/415 · 2.19710 | 54/415 · 2.19683 | 244/2080 (11.73%) | 2.19754 |
| knn dim | 44/416 · 2.20173 | 56/418 · 2.19701 | 45/416 · 2.19786 | 52/415 · 2.19812 | 46/415 · 2.19725 | 243/2080 (11.68%) | 2.19839 |
| knn float bits | 40/416 · 2.19891 | 42/418 · 2.19710 | 40/416 · 2.19826 | 40/415 · 2.19797 | 42/415 · 2.19741 | 204/2080 (9.81%) | 2.19793 |
| knn forensic | 44/416 · 2.19732 | 50/418 · 2.20680 | 42/416 · 2.19940 | 56/415 · 2.19507 | 53/415 · 2.19738 | 245/2080 (11.78%) | 2.19920 |
| knn morph | 52/416 · 2.21025 | 49/418 · 2.19348 | 46/416 · 2.19611 | 47/415 · 2.19567 | 52/415 · 2.19874 | 246/2080 (11.83%) | 2.19885 |
| knn notch | 45/416 · 2.20258 | 50/418 · 2.19350 | 56/416 · 2.19321 | 49/415 · 2.20106 | 46/415 · 2.19853 | 246/2080 (11.83%) | 2.19777 |
| knn radon | 41/416 · 2.20666 | 51/418 · 2.20527 | 51/416 · 2.19664 | 46/415 · 2.19763 | 55/415 · 2.19774 | 244/2080 (11.73%) | 2.20080 |
| knn rank1 | 45/416 · 2.19839 | 43/418 · 2.19663 | 57/416 · 2.19535 | 51/415 · 2.19598 | 56/415 · 2.19993 | 252/2080 (12.12%) | 2.19726 |
| knn rank2 | 43/416 · 2.20263 | 37/418 · 2.19697 | 50/416 · 2.19815 | 43/415 · 2.19674 | 59/415 · 2.19552 | 232/2080 (11.15%) | 2.19801 |
| knn rank3 | 38/416 · 2.20342 | 39/418 · 2.19846 | 52/416 · 2.19824 | 50/415 · 2.19682 | 55/415 · 2.19657 | 234/2080 (11.25%) | 2.19870 |
| knn rank4 | 47/416 · 2.20202 | 45/418 · 2.19764 | 46/416 · 2.19877 | 52/415 · 2.19687 | 50/415 · 2.19596 | 240/2080 (11.54%) | 2.19825 |
| Rank-five cosine neighbours | 54/416 · 2.20091 | 49/418 · 2.19804 | 65/416 · 2.19701 | 59/415 · 2.19490 | 49/415 · 2.20718 | 276/2080 (13.27%) | 2.19960 |
| knn rank6 | 38/416 · 2.20354 | 48/418 · 2.19726 | 37/416 · 2.19954 | 43/415 · 2.19826 | 46/415 · 2.19851 | 212/2080 (10.19%) | 2.19942 |
| knn rank7 | 39/416 · 2.19937 | 50/418 · 2.19717 | 36/416 · 2.19804 | 43/415 · 2.19781 | 48/415 · 2.19747 | 216/2080 (10.38%) | 2.19797 |
| knn rank8 | 52/416 · 2.19840 | 47/418 · 2.19735 | 41/416 · 2.20666 | 47/415 · 2.19733 | 50/415 · 2.19704 | 237/2080 (11.39%) | 2.19936 |
| knn raw | 47/416 · 2.19961 | 46/418 · 2.19962 | 59/416 · 2.19493 | 49/415 · 2.19677 | 63/415 · 2.19386 | 264/2080 (12.69%) | 2.19696 |
| knn rect bar | 48/416 · 2.19750 | 49/418 · 2.19719 | 38/416 · 2.19788 | 47/415 · 2.19742 | 42/415 · 2.20105 | 224/2080 (10.77%) | 2.19821 |
| knn source | 34/416 · 2.19883 | 43/418 · 2.19782 | 45/416 · 2.20272 | 36/415 · 2.19755 | 51/415 · 2.19815 | 209/2080 (10.05%) | 2.19902 |
| knn wings | 47/416 · 2.20125 | 45/418 · 2.19724 | 46/416 · 2.20283 | 44/415 · 2.19703 | 58/415 · 2.19354 | 240/2080 (11.54%) | 2.19838 |
| krr bar | 46/416 · 2.20262 | 40/418 · 2.20342 | 50/416 · 2.19720 | 40/415 · 2.19910 | 61/415 · 2.19663 | 237/2080 (11.39%) | 2.19980 |
| krr dim | 47/416 · 2.21249 | 49/418 · 2.19226 | 49/416 · 2.19529 | 60/415 · 2.19219 | 54/415 · 2.19334 | 259/2080 (12.45%) | 2.19711 |
| krr float bits | 36/416 · 2.20402 | 49/418 · 2.19716 | 43/416 · 2.20172 | 42/415 · 2.19727 | 47/415 · 2.19823 | 217/2080 (10.43%) | 2.19968 |
| krr forensic | 41/416 · 2.19576 | 48/418 · 2.20129 | 45/416 · 2.19719 | 48/415 · 2.19567 | 50/415 · 2.19703 | 232/2080 (11.15%) | 2.19739 |
| krr morph | 47/416 · 2.19729 | 45/418 · 2.20331 | 47/416 · 2.19725 | 57/415 · 2.19718 | 58/415 · 2.19628 | 254/2080 (12.21%) | 2.19827 |
| krr notch | 49/416 · 2.19880 | 35/418 · 2.20034 | 58/416 · 2.19721 | 57/415 · 2.20308 | 50/415 · 2.20375 | 249/2080 (11.97%) | 2.20063 |
| krr rank2 | 37/416 · 2.20988 | 43/418 · 2.20160 | 60/416 · 2.19310 | 66/415 · 2.19312 | 53/415 · 2.19273 | 259/2080 (12.45%) | 2.19809 |
| krr rank3 | 45/416 · 2.20115 | 43/418 · 2.20128 | 61/416 · 2.19680 | 59/415 · 2.19537 | 54/415 · 2.19192 | 262/2080 (12.60%) | 2.19731 |
| krr wings | 44/416 · 2.19820 | 38/418 · 2.20398 | 50/416 · 2.19913 | 52/415 · 2.19504 | 60/415 · 2.19310 | 244/2080 (11.73%) | 2.19790 |
| multi rank knn | 44/416 · 2.20250 | 58/418 · 2.19555 | 48/416 · 2.19724 | 60/415 · 2.19572 | 48/415 · 2.19514 | 258/2080 (12.40%) | 2.19723 |
| prior | 42/416 · 2.19786 | 40/418 · 2.20076 | 37/416 · 2.19588 | 41/415 · 2.19877 | 33/415 · 2.20551 | 193/2080 (9.28%) | 2.19976 |
| Rank two, all 2,080 references | 45/416 · 2.20045 | 60/418 · 2.19260 | 58/416 · 2.19352 | 58/415 · 2.19344 | 50/415 · 2.19772 | 271/2080 (13.03%) | 2.19554 |
| svm bar | 41/416 · 2.19909 | 31/418 · 2.19744 | 40/416 · 2.19722 | 41/415 · 2.20202 | 48/415 · 2.19597 | 201/2080 (9.66%) | 2.19835 |
| svm dim | 41/416 · 2.20353 | 46/418 · 2.19640 | 47/416 · 2.19670 | 60/415 · 2.19757 | 53/415 · 2.19652 | 247/2080 (11.88%) | 2.19814 |
| svm float bits | 45/416 · 2.19863 | 47/418 · 2.19723 | 44/416 · 2.19723 | 35/415 · 2.19831 | 54/415 · 2.19723 | 225/2080 (10.82%) | 2.19773 |
| svm forensic | 53/416 · 2.19554 | 45/418 · 2.20045 | 57/416 · 2.19722 | 54/415 · 2.19636 | 42/415 · 2.19723 | 251/2080 (12.07%) | 2.19736 |
| svm morph | 51/416 · 2.19960 | 52/418 · 2.19773 | 47/416 · 2.19716 | 54/415 · 2.19722 | 48/415 · 2.19714 | 252/2080 (12.12%) | 2.19777 |
| svm notch | 45/416 · 2.19898 | 38/418 · 2.20329 | 55/416 · 2.19722 | 54/415 · 2.20682 | 40/415 · 2.19793 | 232/2080 (11.15%) | 2.20085 |
| svm rank2 | 45/416 · 2.20235 | 35/418 · 2.19722 | 49/416 · 2.19705 | 45/415 · 2.20143 | 53/415 · 2.19537 | 227/2080 (10.91%) | 2.19868 |
| svm rank3 | 45/416 · 2.19955 | 33/418 · 2.19748 | 54/416 · 2.19722 | 42/415 · 2.20382 | 46/415 · 2.19722 | 220/2080 (10.58%) | 2.19905 |
| svm wings | 49/416 · 2.20075 | 43/418 · 2.19722 | 42/416 · 2.19896 | 51/415 · 2.19722 | 51/415 · 2.19722 | 236/2080 (11.35%) | 2.19828 |

### 7.2. Adaptive residual neighbours

| Model | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 | Pooled accuracy | Pooled NLL |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| local residual metric | 45/416 · 2.20553 | 42/418 · 2.19750 | 37/416 · 2.25383 | 53/415 · 2.19588 | 58/415 · 2.19780 | 235/2080 (11.30%) | 2.21011 |
| residual multiview vote | 49/416 · 2.19754 | 63/418 · 2.19551 | 54/416 · 2.19624 | 50/415 · 2.19641 | 59/415 · 2.19668 | 275/2080 (13.22%) | 2.19648 |
| residual pair reliability | 49/416 · 2.19720 | 52/418 · 2.19724 | 39/416 · 2.19723 | 50/415 · 2.19722 | 54/415 · 2.19720 | 244/2080 (11.73%) | 2.19722 |

### 7.3. Neural and metric models

| Model | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 | Pooled accuracy | Pooled NLL |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| cnn polar | 51/416 · 2.19695 | 47/418 · 2.19742 | 41/416 · 2.19723 | 57/415 · 2.19764 | 46/415 · 2.19824 | 242/2080 (11.63%) | 2.19750 |
| cnn radon | 46/416 · 2.19807 | 32/418 · 2.20630 | 38/416 · 2.19723 | 45/415 · 2.19422 | 44/415 · 2.19722 | 205/2080 (9.86%) | 2.19862 |
| cnn rank2 | 49/416 · 2.20084 | 40/418 · 2.19788 | 37/416 · 2.19723 | 53/415 · 2.19593 | 42/415 · 2.19722 | 221/2080 (10.62%) | 2.19782 |
| cnn raw | 38/416 · 2.20979 | 42/418 · 2.19722 | 36/416 · 2.19724 | 59/415 · 2.19722 | 50/415 · 2.19722 | 225/2080 (10.82%) | 2.19974 |
| cnn wings | 44/416 · 2.19625 | 43/418 · 2.19721 | 35/416 · 2.19724 | 55/415 · 2.19503 | 57/415 · 2.19723 | 234/2080 (11.25%) | 2.19659 |
| lmnn rank2 | 37/416 · 2.19833 | 36/418 · 2.19951 | 52/416 · 2.19697 | 45/415 · 2.19693 | 49/415 · 2.19577 | 219/2080 (10.53%) | 2.19751 |
| mlp amplitude | 51/416 · 2.19789 | 48/418 · 2.20379 | 46/416 · 2.19733 | 34/415 · 2.20304 | 39/415 · 2.19726 | 218/2080 (10.48%) | 2.19986 |
| mlp morph | 49/416 · 2.19782 | 50/418 · 2.19824 | 43/416 · 2.19722 | 55/415 · 2.19714 | 40/415 · 2.19720 | 237/2080 (11.39%) | 2.19753 |
| mlp rank2 | 51/416 · 2.19748 | 46/418 · 2.20419 | 61/416 · 2.19453 | 43/415 · 2.19641 | 41/415 · 2.19708 | 242/2080 (11.63%) | 2.19794 |
| mlp rank3 | 48/416 · 2.19811 | 45/418 · 2.20197 | 51/416 · 2.19563 | 50/415 · 2.19651 | 44/415 · 2.19711 | 238/2080 (11.44%) | 2.19787 |
| mlp raw | 56/416 · 2.19764 | 56/418 · 2.19696 | 48/416 · 2.19742 | 47/415 · 2.19742 | 41/415 · 2.19754 | 248/2080 (11.92%) | 2.19739 |
| mlp wings | 44/416 · 2.19993 | 45/418 · 2.20576 | 49/416 · 2.19720 | 59/415 · 2.19667 | 44/415 · 2.19695 | 241/2080 (11.59%) | 2.19931 |
| nca rank2 | 38/416 · 2.20018 | 38/418 · 2.19983 | 56/416 · 2.19535 | 50/415 · 2.19708 | 43/415 · 2.19706 | 225/2080 (10.82%) | 2.19790 |
| supcon rank2 | 43/416 · 2.19855 | 43/418 · 2.20132 | 42/416 · 2.19692 | 43/415 · 2.19664 | 56/415 · 2.19325 | 227/2080 (10.91%) | 2.19734 |
| triplet wings | 44/416 · 2.21184 | 46/418 · 2.20028 | 51/416 · 2.19700 | 53/415 · 2.19646 | 45/415 · 2.20633 | 239/2080 (11.49%) | 2.20238 |

### 7.4. Independently verified source models

| Model | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 | Pooled accuracy | Pooled NLL |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Rank two, verified inverse | 45/416 · 2.20045 | 60/418 · 2.19260 | 58/416 · 2.19352 | 58/415 · 2.19344 | 50/415 · 2.19772 | 271/2080 (13.03%) | 2.19554 |
| local / cert cross ac | 44/416 · 2.19999 | 44/418 · 2.19806 | 58/416 · 2.19630 | 49/415 · 2.19778 | 53/415 · 2.19605 | 248/2080 (11.92%) | 2.19764 |
| local / cert dim | 38/416 · 2.19825 | 39/418 · 2.19747 | 48/416 · 2.19789 | 57/415 · 2.19720 | 50/415 · 2.19628 | 232/2080 (11.15%) | 2.19742 |
| local / cert float | 42/416 · 2.20449 | 44/418 · 2.19701 | 34/416 · 2.19847 | 41/415 · 2.19817 | 42/415 · 2.19805 | 203/2080 (9.76%) | 2.19924 |
| local / cert ghost | 37/416 · 2.20337 | 42/418 · 2.19783 | 40/416 · 2.19822 | 41/415 · 2.19850 | 57/415 · 2.19633 | 217/2080 (10.43%) | 2.19885 |
| local / cert micro | 39/416 · 2.19696 | 36/418 · 2.20003 | 53/416 · 2.19667 | 46/415 · 2.19777 | 47/415 · 2.19532 | 221/2080 (10.62%) | 2.19735 |
| local / cert rank2 | 45/416 · 2.20221 | 53/418 · 2.19681 | 54/416 · 2.19681 | 42/415 · 2.19734 | 60/415 · 2.19637 | 254/2080 (12.21%) | 2.19791 |
| ridge / cert cross ac | 41/416 · 2.21330 | 39/418 · 2.21354 | 44/416 · 2.19708 | 48/415 · 2.19663 | 52/415 · 2.19677 | 224/2080 (10.77%) | 2.20348 |
| ridge / cert dim | 51/416 · 2.22562 | 44/418 · 2.19970 | 51/416 · 2.19706 | 53/415 · 2.19453 | 57/415 · 2.19406 | 256/2080 (12.31%) | 2.20220 |
| ridge / cert float | 39/416 · 2.20126 | 45/418 · 2.19714 | 40/416 · 2.19915 | 40/415 · 2.19729 | 46/415 · 2.19733 | 210/2080 (10.10%) | 2.19843 |
| ridge / cert ghost | 53/416 · 2.20004 | 35/418 · 2.20323 | 54/416 · 2.19778 | 47/415 · 2.19764 | 42/415 · 2.19721 | 231/2080 (11.11%) | 2.19919 |
| ridge / cert micro | 43/416 · 2.19735 | 41/418 · 2.19788 | 45/416 · 2.19784 | 44/415 · 2.20550 | 44/415 · 2.19819 | 217/2080 (10.43%) | 2.19935 |
| ridge / cert rank2 | 50/416 · 2.20160 | 35/418 · 2.19831 | 53/416 · 2.19696 | 50/415 · 2.19707 | 49/415 · 2.19663 | 237/2080 (11.39%) | 2.19812 |
| trees / cert micro | 44/416 · 2.19761 | 55/418 · 2.22083 | 46/416 · 2.19699 | 48/415 · 2.19512 | 43/415 · 2.20433 | 236/2080 (11.35%) | 2.20300 |

### 7.5. Ordinary and synthetic spectral transfer

| Model | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 | Pooled accuracy | Pooled NLL |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| ordinary rank2 | 46/416 · 2.19784 | 48/418 · 2.19682 | 47/416 · 2.19718 | 48/415 · 2.19768 | 41/415 · 2.19790 | 230/2080 (11.06%) | 2.19748 |
| ordinary raw | 49/416 · 2.19716 | 43/418 · 2.19918 | 57/416 · 2.19601 | 46/415 · 2.19818 | 45/415 · 2.20181 | 240/2080 (11.54%) | 2.19847 |
| ordinary raw on rank2 | 38/416 · 2.19889 | 50/418 · 2.19686 | 60/416 · 2.19592 | 48/415 · 2.19821 | 32/415 · 2.19826 | 228/2080 (10.96%) | 2.19763 |
| ordinary raw on wings | 37/416 · 2.20437 | 45/418 · 2.19788 | 41/416 · 2.19842 | 37/415 · 2.19851 | 46/415 · 2.19739 | 206/2080 (9.90%) | 2.19931 |
| ordinary wings | 48/416 · 2.19706 | 41/418 · 2.19793 | 56/416 · 2.19614 | 44/415 · 2.19789 | 50/415 · 2.19702 | 239/2080 (11.49%) | 2.19721 |
| overlay rank2 | 52/416 · 2.19696 | 53/418 · 2.19720 | 57/416 · 2.19725 | 45/415 · 2.20146 | 42/415 · 2.19745 | 249/2080 (11.97%) | 2.19806 |
| overlay raw | 45/416 · 2.21415 | 51/418 · 2.19667 | 36/416 · 2.19746 | 40/415 · 2.20822 | 50/415 · 2.19639 | 222/2080 (10.67%) | 2.20257 |
| overlay wings | 42/416 · 2.21401 | 44/418 · 2.19641 | 46/416 · 2.20078 | 35/415 · 2.19814 | 47/415 · 2.19740 | 214/2080 (10.29%) | 2.20135 |

### 7.6. Synthetic dim-source readers

| Model | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 | Pooled accuracy | Pooled NLL |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| clean digit on ghost | 40/416 · 2.20214 | 45/418 · 2.19801 | 39/416 · 2.19827 | 44/415 · 2.19789 | 47/415 · 2.19750 | 215/2080 (10.34%) | 2.19876 |
| ghost source shape | 41/416 · 2.20416 | 37/418 · 2.20353 | 45/416 · 2.19757 | 43/415 · 2.19722 | 47/415 · 2.19713 | 213/2080 (10.24%) | 2.19993 |
| ghost source spectrum | 48/416 · 2.19740 | 43/418 · 2.19900 | 54/416 · 2.19706 | 51/415 · 2.20102 | 38/415 · 2.19618 | 234/2080 (11.25%) | 2.19813 |

### 7.7. Historical teacher diagnostics

| Model | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 | Pooled accuracy | Pooled NLL |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| teacher cart native gbdt | 52/416 · 2.20577 | 39/418 · 2.19733 | 53/416 · 2.19709 | 52/415 · 2.19678 | 57/415 · 2.19502 | 253/2080 (12.16%) | 2.19840 |
| teacher cart native linear | 42/416 · 2.20021 | 40/418 · 2.19729 | 63/416 · 2.19592 | 61/415 · 2.19688 | 44/415 · 2.19481 | 250/2080 (12.02%) | 2.19702 |
| teacher cart native mlp | 42/416 · 2.19745 | 48/418 · 2.19682 | 46/416 · 2.20081 | 44/415 · 2.19949 | 42/415 · 2.20162 | 222/2080 (10.67%) | 2.19923 |
| teacher cart native smooth mlp | 38/416 · 2.19732 | 53/418 · 2.19604 | 46/416 · 2.19761 | 52/415 · 2.19665 | 56/415 · 2.19489 | 245/2080 (11.78%) | 2.19650 |
| teacher cart native svm | 43/416 · 2.19727 | 54/418 · 2.19726 | 55/416 · 2.19719 | 58/415 · 2.19713 | 51/415 · 2.19722 | 261/2080 (12.55%) | 2.19722 |
| teacher cart native tune | 52/416 · 2.19741 | 54/418 · 2.19702 | 52/416 · 2.19711 | 57/415 · 2.19554 | 39/415 · 2.19508 | 254/2080 (12.21%) | 2.19643 |
| teacher cart residual gbdt | 38/416 · 2.20147 | 53/418 · 2.19695 | 46/416 · 2.20081 | 54/415 · 2.19547 | 43/415 · 2.19749 | 234/2080 (11.25%) | 2.19844 |
| teacher cart residual linear | 38/416 · 2.20096 | 43/418 · 2.19709 | 58/416 · 2.19700 | 52/415 · 2.19428 | 58/415 · 2.19694 | 249/2080 (11.97%) | 2.19726 |
| teacher cart residual mlp | 53/416 · 2.19665 | 55/418 · 2.19673 | 49/416 · 2.19989 | 54/415 · 2.19703 | 57/415 · 2.19608 | 268/2080 (12.88%) | 2.19728 |
| teacher cart residual smooth mlp | 42/416 · 2.19817 | 51/418 · 2.19670 | 57/416 · 2.19649 | 46/415 · 2.19665 | 45/415 · 2.19641 | 241/2080 (11.59%) | 2.19689 |
| teacher cart residual svm | 41/416 · 2.19745 | 38/418 · 2.19773 | 47/416 · 2.19837 | 49/415 · 2.19723 | 44/415 · 2.19727 | 219/2080 (10.53%) | 2.19761 |
| teacher cart residual tune | 32/416 · 2.20134 | 41/418 · 2.19715 | 59/416 · 2.19694 | 48/415 · 2.19707 | 53/415 · 2.19716 | 233/2080 (11.20%) | 2.19793 |
| teacher polar native gbdt | 40/416 · 2.19766 | 52/418 · 2.19706 | 37/416 · 2.19766 | 50/415 · 2.19696 | 50/415 · 2.19710 | 229/2080 (11.01%) | 2.19729 |
| teacher polar native linear | 40/416 · 2.19742 | 34/418 · 2.19732 | 43/416 · 2.19742 | 55/415 · 2.19455 | 49/415 · 2.19702 | 221/2080 (10.62%) | 2.19675 |
| teacher polar native mlp | 42/416 · 2.19886 | 47/418 · 2.19750 | 49/416 · 2.19764 | 46/415 · 2.19578 | 57/415 · 2.19399 | 241/2080 (11.59%) | 2.19675 |
| teacher polar native smooth mlp | 40/416 · 2.19828 | 42/418 · 2.20237 | 41/416 · 2.19820 | 51/415 · 2.19672 | 43/415 · 2.20013 | 217/2080 (10.43%) | 2.19914 |
| teacher polar native svm | 41/416 · 2.19727 | 41/418 · 2.19724 | 42/416 · 2.19723 | 56/415 · 2.19717 | 48/415 · 2.19577 | 228/2080 (10.96%) | 2.19694 |
| teacher polar native tune | 46/416 · 2.19785 | 48/418 · 2.19720 | 51/416 · 2.19986 | 46/415 · 2.19722 | 46/415 · 2.20004 | 237/2080 (11.39%) | 2.19843 |
| teacher polar residual gbdt | 48/416 · 2.19712 | 47/418 · 2.21029 | 50/416 · 2.19720 | 43/415 · 2.20041 | 46/415 · 2.19337 | 234/2080 (11.25%) | 2.19969 |
| teacher polar residual linear | 44/416 · 2.19787 | 33/418 · 2.20758 | 42/416 · 2.19715 | 48/415 · 2.19689 | 55/415 · 2.19701 | 222/2080 (10.67%) | 2.19931 |
| teacher polar residual mlp | 45/416 · 2.19776 | 46/418 · 2.19952 | 33/416 · 2.19840 | 52/415 · 2.19712 | 54/415 · 2.19617 | 230/2080 (11.06%) | 2.19780 |
| teacher polar residual smooth mlp | 42/416 · 2.19849 | 45/418 · 2.19728 | 55/416 · 2.19626 | 50/415 · 2.19750 | 61/415 · 2.19351 | 253/2080 (12.16%) | 2.19661 |
| teacher polar residual svm | 56/416 · 2.19718 | 47/418 · 2.20409 | 53/416 · 2.19725 | 42/415 · 2.19726 | 44/415 · 2.19717 | 242/2080 (11.63%) | 2.19860 |
| teacher polar residual tune | 38/416 · 2.19778 | 45/418 · 2.20000 | 45/416 · 2.19730 | 46/415 · 2.19733 | 45/415 · 2.19881 | 219/2080 (10.53%) | 2.19825 |
| teacher source native gbdt | 36/416 · 2.19758 | 41/418 · 2.20293 | 37/416 · 2.19803 | 45/415 · 2.19735 | 51/415 · 2.19718 | 210/2080 (10.10%) | 2.19862 |
| teacher source native linear | 41/416 · 2.19742 | 46/418 · 2.19745 | 46/416 · 2.19717 | 46/415 · 2.19718 | 47/415 · 2.19717 | 226/2080 (10.87%) | 2.19728 |
| teacher source native mlp | 38/416 · 2.19827 | 56/418 · 2.19658 | 37/416 · 2.20212 | 57/415 · 2.19591 | 55/415 · 2.19544 | 243/2080 (11.68%) | 2.19767 |
| teacher source native smooth mlp | 41/416 · 2.21995 | 58/418 · 2.19633 | 53/416 · 2.19643 | 51/415 · 2.19623 | 52/415 · 2.19542 | 255/2080 (12.26%) | 2.20087 |
| teacher source native svm | 42/416 · 2.19722 | 34/418 · 2.20012 | 49/416 · 2.19899 | 58/415 · 2.19713 | 52/415 · 2.19676 | 235/2080 (11.30%) | 2.19805 |
| teacher source native tune | 47/416 · 2.20274 | 57/418 · 2.19746 | 59/416 · 2.19722 | 62/415 · 2.19944 | 39/415 · 2.19727 | 264/2080 (12.69%) | 2.19883 |
| teacher source residual gbdt | 50/416 · 2.19726 | 32/418 · 2.19740 | 39/416 · 2.19764 | 53/415 · 2.19686 | 41/415 · 2.19747 | 215/2080 (10.34%) | 2.19733 |
| teacher source residual linear | 49/416 · 2.19573 | 55/418 · 2.19733 | 47/416 · 2.19716 | 54/415 · 2.19693 | 40/415 · 2.19731 | 245/2080 (11.78%) | 2.19689 |
| teacher source residual mlp | 43/416 · 2.20029 | 45/418 · 2.20143 | 48/416 · 2.19786 | 51/415 · 2.19562 | 47/415 · 2.19642 | 234/2080 (11.25%) | 2.19833 |
| teacher source residual smooth mlp | 40/416 · 2.19775 | 49/418 · 2.19811 | 43/416 · 2.19780 | 61/415 · 2.19538 | 39/415 · 2.19829 | 232/2080 (11.15%) | 2.19747 |
| teacher source residual svm | 37/416 · 2.19725 | 50/418 · 2.19717 | 49/416 · 2.19717 | 51/415 · 2.19681 | 47/415 · 2.19696 | 234/2080 (11.25%) | 2.19707 |
| teacher source residual tune | 40/416 · 2.19928 | 54/418 · 2.19676 | 40/416 · 2.19746 | 52/415 · 2.19727 | 47/415 · 2.19726 | 233/2080 (11.20%) | 2.19761 |

### 7.8. Original-cohort conditional diagnostics

| Model | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 | Pooled accuracy | Pooled NLL |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| failed242 dim | 4/45 · 2.20148 | 6/48 · 2.18700 | 6/49 · 2.19626 | 7/55 · 2.20495 | 4/45 · 2.19783 | 27/242 (11.16%) | 2.19766 |
| failed242 float bits | 3/45 · 2.25855 | 4/48 · 2.19732 | 2/49 · 2.20779 | 5/55 · 2.19748 | 4/45 · 2.26091 | 18/242 (7.44%) | 2.22269 |
| failed242 forensic | 3/45 · 2.21613 | 5/48 · 2.19385 | 4/49 · 2.19765 | 4/55 · 2.27545 | 5/45 · 2.19718 | 21/242 (8.68%) | 2.21793 |
| failed242 morph | 3/45 · 2.20235 | 4/48 · 2.28994 | 5/49 · 2.19657 | 5/55 · 2.19726 | 12/45 · 2.19632 | 29/242 (11.98%) | 2.21627 |
| failed242 rank2 | 4/45 · 2.19812 | 5/48 · 2.19698 | 7/49 · 2.19669 | 9/55 · 2.19761 | 5/45 · 2.19724 | 30/242 (12.40%) | 2.19732 |
| failed242 wings | 4/45 · 2.19743 | 5/48 · 2.20695 | 6/49 · 2.19541 | 6/55 · 2.20309 | 7/45 · 2.19675 | 28/242 (11.57%) | 2.20007 |
| verified1838 dim | 43/371 · 2.21492 | 49/370 · 2.19319 | 43/367 · 2.19583 | 47/360 · 2.19413 | 53/370 · 2.18833 | 235/1838 (12.79%) | 2.19731 |
| verified1838 float bits | 33/371 · 2.20372 | 34/370 · 2.19703 | 31/367 · 2.19908 | 37/360 · 2.19740 | 44/370 · 2.19739 | 179/1838 (9.74%) | 2.19893 |
| verified1838 forensic | 36/371 · 2.19736 | 41/370 · 2.19754 | 42/367 · 2.19724 | 37/360 · 2.19786 | 41/370 · 2.19721 | 197/1838 (10.72%) | 2.19744 |
| verified1838 morph | 40/371 · 2.19719 | 42/370 · 2.19673 | 48/367 · 2.19673 | 43/360 · 2.19932 | 44/370 · 2.19281 | 217/1838 (11.81%) | 2.19654 |
| verified1838 rank2 | 41/371 · 2.20210 | 36/370 · 2.19969 | 54/367 · 2.19698 | 48/360 · 2.19527 | 37/370 · 2.19005 | 216/1838 (11.75%) | 2.19683 |
| verified1838 wings | 38/371 · 2.20209 | 46/370 · 2.19944 | 38/367 · 2.19667 | 54/360 · 2.19679 | 54/370 · 2.18658 | 230/1838 (12.51%) | 2.19631 |

### 7.9. Literal historical reference-bank replay

| Model | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 | Pooled accuracy | Pooled NLL |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Rank two, original 1,838 references | 44/416 · 2.20099 | 60/418 · 2.19260 | 56/416 · 2.19458 | 52/415 · 2.19665 | 53/415 · 2.19612 | 265/2080 (12.74%) | 2.19619 |

