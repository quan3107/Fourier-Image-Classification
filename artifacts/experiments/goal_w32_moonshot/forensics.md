# Physics audit

## 1. Split and inference

The manifest hash matched the frozen SHA-256. We read the training and validation memberships. The training 90th percentile of the streak score was 0.84618890. It marks 446 of 4,500 validation images as streaks. A fixed threshold of 0.85 marks 2,080 training images and 442 validation images. Four validation images lie between the thresholds.

## 2. Streak signal

We estimated each ridge direction from the second angular moment of the decompressed power outside the central 1.5 frequency bins. The descriptors include direction, angular coherence, power-weighted transverse width, and intensity summaries over radial bands. We masked pixels within 2.25 bins of the ridge and also filled them from surrounding off-ridge log intensities using normalized Gaussian smoothing. A second view retains the central four-bin disk and excludes the constant central pixel.

We fitted logistic, ridge, 15-neighbour, Gaussian-kernel SVM and small neural-network classifiers on seven views, then fitted a small convolutional classifier on raw and filled images. Each fit used only the 2,080 training streaks. We standardized each classical view with its training statistics. For the 37 fixed predictors we permuted the validation labels 20,000 times, exchanging equal-size image groups together. The family-adjusted test compares the observed count with the best of all 37 predictors in each permutation.

The central-ring logistic model had the largest count, 56/446 (12.56%). Its one-sided unadjusted permutation p was 0.1956 and its family-adjusted p was 0.9797. No single probe had an unadjusted p below 0.05. Restricting evaluation to the 442 spectra at or above 0.85 gave a minimum unadjusted p of 0.2289. Under independent Bernoulli sampling, a one-sided Bonferroni-adjusted exact upper bound on the best of these 37 predictors is 17.9%. Group-preserving permutations provide the primary inference. A larger sample or a different predictor could reveal weaker structure.

At uniform guessing, the expected number of correct streaks is 446/9 = 49.56. Exactly 50 correct streaks allow 144 ordinary errors to meet 3,960/4,500. At 49 correct streaks the allowance is 143. The ordinary accuracy required is thus about 96.45%. The best possible expected overall accuracy under independent uniform streak labels and perfect ordinary prediction would be 91.19%. This assumption permits 88%. The three archived W48 seeds need 31, 60 and 38 additional correct images respectively to reach 88% individually.

![Streak classification results](streak_probes.png)

## 3. Ordinary error morphology

The seed-42 W48 checkpoint made 46 f/k swaps, 12 f/g swaps and 12 c/e swaps. We fitted inverse-distance-weighted five-neighbour probes separately within each class pair. This diagnostic is conditional on knowing the pair. A correction counts a W48 within-pair swap recovered by the two-class probe. A regression counts a previously correct W48 decision the probe loses.

| Pair | View | Pair accuracy | Swaps corrected | Previously correct decisions lost |
|---|---|---:|---:|---:|
| f/k | half plane | 83.28% | 17 | 109 |
| f/k | amplitude | 87.46% | 15 | 69 |
| f/k | power | 83.61% | 17 | 104 |
| f/k | autocorrelation | 83.17% | 20 | 112 |
| f/k | polar | 85.48% | 15 | 87 |
| f/k | log polar | 87.46% | 20 | 74 |
| f/k | central | 86.03% | 12 | 77 |
| f/k | radial normalized | 69.53% | 23 | 237 |
| f/k | gradient | 79.32% | 16 | 143 |
| f/k | laplacian | 75.58% | 21 | 183 |
| f/g | half plane | 93.93% | 3 | 29 |
| f/g | amplitude | 95.34% | 2 | 20 |
| f/g | power | 93.50% | 6 | 41 |
| f/g | autocorrelation | 94.47% | 6 | 33 |
| f/g | polar | 95.45% | 3 | 17 |
| f/g | log polar | 96.42% | 4 | 11 |
| f/g | central | 95.23% | 1 | 17 |
| f/g | radial normalized | 82.12% | 4 | 140 |
| f/g | gradient | 89.06% | 3 | 75 |
| f/g | laplacian | 79.20% | 3 | 165 |
| c/e | half plane | 90.45% | 4 | 68 |
| c/e | amplitude | 96.78% | 6 | 17 |
| c/e | power | 93.56% | 5 | 44 |
| c/e | autocorrelation | 93.56% | 4 | 44 |
| c/e | polar | 93.67% | 1 | 37 |
| c/e | log polar | 95.17% | 3 | 25 |
| c/e | central | 95.74% | 5 | 24 |
| c/e | radial normalized | 65.71% | 5 | 285 |
| c/e | gradient | 84.58% | 6 | 122 |
| c/e | laplacian | 78.25% | 9 | 178 |

Log-polar sampling places more measurements near the central peak, where many of the class pairs differ. The direct-space autocorrelation describes how strongly an image overlaps displaced copies of itself. Both views recover 20 f/k swaps. The number of regressions rules out substituting either two-class probe wholesale. Dividing each radius by its mean severely degrades all three class-pair results, which supports keeping absolute radial contrast.

![First validation example in each W48 confusion direction and training class means](ordinary_error_views.png)

## 4. Source-space experiment

We alternated the measured Fourier magnitude with a compact nonnegative spatial constraint, using 100 hybrid input-output and error-reduction updates. The figure uses the first training example in each class. It shows different admissible stroke arrangements across initializations. Its percentages are relative errors in the recovered Fourier magnitudes. The 22-pixel support gave rounded residuals of 2–8% across these examples. This provides a training augmentation hypothesis. Neither the original sources nor their true supports are available for validation. The inverse transform of the assumed decompressed squared magnitudes is exact for that supplied power array. The dataset specification does not independently establish the original compression law.

![Source constraint and initialization sensitivity](phase_retrieval.png)

The source reconstruction follows the alternating constraints in [Fienup (1982)](https://doi.org/10.1364/AO.21.002758). The split, streak definition and W48 score archive come from the project's prior experiments. Experiment implementation and reporting received AI assistance.
