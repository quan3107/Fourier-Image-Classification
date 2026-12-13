# Seed-42 screens

Each row uses the same 4,500 validation images. The training path ran on an NVIDIA L4 from the student dataset. Calibration uses five validation folds as in the archived baseline. The clean gap subtracts validation ordinary accuracy from training ordinary accuracy.

| Configuration | Input and training design | Weights | Ordinary errors | Overall errors | Accuracy | Gap (pp) | Raw / calibrated NLL overall | Train path (s) |
|---|---|---:|---:|---:|---:|---:|---|---:|
| atlas_both | Native subpixels, central crop, polar intensities and autocorrelation | 166,249 | 259 | 661 | 85.3111% | 6.39 | 0.435393 / 0.431494 | 104.66 |
| atlas_source | Same multi-domain input with four fixed source-deformation banks | 166,249 | 206 | 597 | 86.7333% | 4.76 | 0.385338 / 0.380504 | 115.26 |
| fovea_source | 24-pixel central crop, sampled full image, intensity and coordinates | 165,961 | 203 | 588 | 86.9333% | 4.47 | 0.373153 / 0.370134 | 154.72 |
| cylinder_source | Log-polar chart with circular angular padding | 165,673 | 180 | 569 | 87.3556% | 3.73 | 0.359287 / 0.350851 | 174.00 |
| native_live | Native central 24-pixel crop with fresh source deformations | 164,521 | 184 | 570 | 87.3333% | 3.59 | 0.353084 / 0.343754 | 179.67 |
| native_power | Same native architecture with decompressed power Mixup | 164,521 | 173 | 559 | 87.5778% | 3.30 | 0.348668 / 0.341398 | 184.09 |
| polar_live | Circular log-polar CNN with fresh source deformations | 165,673 | 159 | 555 | 87.6667% | 2.66 | 0.347127 / 0.332626 | 209.79 |
| polar_power | Circular log-polar CNN with fresh deformations and power Mixup | 165,673 | 163 | 549 | 87.8000% | 2.83 | 0.347228 / 0.336524 | 222.22 |
| half_source | Half-plane CNN with spatial co-occurrence and a central bypass | 189,121 | 208 | 606 | 86.5333% | 5.07 | 0.384886 / 0.377342 | 197.13 |
| polar_complete | Log-polar CNN with all 514 independent Fourier bins in a second chart | 165,961 | 184 | 575 | 87.2222% | 3.78 | 0.362179 / 0.354863 | 187.51 |
| twins_live | Shared convolutions on separate native and polar charts | 159,369 | 175 | 562 | 87.5111% | 3.36 | 0.352323 / 0.337073 | 225.99 |
| complete_transport | Lossless polar chart with within-class source-mass interpolation | 165,961 | 197 | 589 | 86.9111% | 4.30 | 0.370285 / 0.362595 | 201.96 |
| stacked_double | Joint native and polar input with two training-only teachers | 164,809 | 186 | 581 | 87.0889% | 3.36 | 0.389968 / 0.349524 | 503.63 |
| full_power | Full native grid with a residual five-bin depthwise convolution | 167,017 | 167 | 569 | 87.3556% | 2.92 | 0.345667 / 0.340676 | 279.60 |
| native_repair | Native grid with two-fold, training-only soft-target correction | 164,521 | 176 | 562 | 87.5111% | 2.96 | 0.347364 / 0.340342 | 292.48 |
| polar_cycles | Three cosine learning-rate cycles with late-epoch weight averaging | 165,961 | 161 | 549 | 87.8000% | 2.48 | 0.355121 / 0.335042 | 352.46 |
| polar_consistent | Paired clean and deformed polar charts with probability consistency | 165,961 | 170 | 548 | 87.8222% | 3.56 | 0.350739 / 0.333680 | 407.32 |
| coords_repaired | Coordinate CNN with training-only streak readout correction | 167,945 | 197 | 590 | 86.8889% | 4.74 | 0.426395 / 0.425789 | 217.58 |
| fusion_polar_feature | Polar CNN and half-plane readout distilled from two chart-specific teachers | 194,977 | 157 | 546 | 87.8667% | 2.79 | 0.339508 / 0.331397 | 408.34 |
| polar_neighbors | Training-only nearest-neighbour loss on the polar hidden representation | 165,673 | 160 | 550 | 87.7778% | 2.78 | 0.345737 / 0.334815 | 230.59 |
| polar_wedges | Random attenuation in narrow, centrosymmetric angular wedges | 165,673 | 160 | 546 | 87.8667% | 2.67 | 0.346957 / 0.335362 | 236.41 |
| polar_sam | Two-gradient sharpness-aware training with weight averaging | 165,673 | 3583 | 3975 | 11.6667% | 0.21 | 2.196670 / 2.196669 | 326.51 |
| polar_sam_checked | Two-gradient sharpness-aware updates on the exported backbone with a directly measured loss | 165,673 | 165 | 550 | 87.7778% | 2.69 | 0.348664 / 0.339143 | 279.53 |
| polar_ink | Stroke-thickness variation using two source estimates per training image | 165,673 | 166 | 552 | 87.7333% | 2.74 | 0.348069 / 0.335305 | 242.71 |
| polar_lag | Log-polar power and normalized source autocorrelation sampled on matching angles | 165,961 | 171 | 557 | 87.6222% | 3.09 | 0.348352 / 0.336702 | 237.16 |
| affine_power | Native crop, second-moment-normalized coordinates and original pose features | 165,673 | 173 | 571 | 87.3111% | 3.23 | 0.357703 / 0.351359 | 250.31 |
| polar_inverse | Training-only decoder predicts centered source density up to inversion | 165,673 | 163 | 547 | 87.8444% | 2.90 | 0.348296 / 0.338315 | 247.64 |
| polar_shallow | Four polar convolution blocks with a five-bin stem and a wider positional readout | 187,729 | 166 | 549 | 87.8000% | 2.67 | 0.350024 / 0.339414 | 237.44 |
| attention | Eight radial and angular pooling regions learn complementary local features | 189,161 | 153 | 534 | 88.1333% | 3.04 | 0.336497 / 0.331489 | 421.28 |
| attention_end_to_end | Polar convolutions and eight regional pooling heads trained jointly from scratch | 189,161 | 171 | 563 | 87.4889% | 3.41 | 0.349803 / 0.341562 | 269.04 |
| attention_consensus | Third independently seeded polar teacher and whole-network fine-tuning | 189,161 | 154 | 531 | 88.2000% | 3.16 | 0.336193 / 0.330598 | 588.20 |
| attention_refined | Late polar filters and pooling weights refined on two independent source deformation banks | 189,161 | 149 | 531 | 88.2000% | 3.11 | 0.336065 / 0.331084 | 463.56 |
| bottleneck_hard | A 24-dimensional spectral projection and 448-unit readout with 36% label supervision | 196,673 | 155 | 543 | 87.9333% | 3.51 | 0.338368 / 0.336621 | 415.03 |
| attention_xla | Training-only teacher distillation and compact readout | 189,161 | 153 | 534 | 88.1333% | 3.04 | 0.336498 / 0.331490 | 413.66 |

## How to interpret the comparisons

The native live and native power runs held the model, seed, epoch budget and deformation recipe fixed. Changing the mixing domain from the supplied intensities to decompressed power reduced ordinary errors from 184 to 173 and overall errors from 570 to 559. The initial multi-domain comparison changed both the source augmentation and the epoch budget. Its improvement cannot be attributed wholly to either change.

The circular polar model represents radius on a logarithmic grid and angle over a half turn. Circular padding makes features continuous across the two ends of that angular interval. A 12-bin angular margin in the exported model supplies equivalent boundary context through the entire convolution stack. The cropped array and the polar chart emphasize different parts of the image. Their equal score average reached 3,964/4,500 on seed 42 with 330,194 trainable parameters. This is evidence for single-model distillation and establishes a validation-set example above 88%.

The source-space classifier on two phase-retrieval initializations made 237 ordinary and 633 overall errors. The held-out images were used only for evaluation of this teacher. The independent source-estimation and training outputs are in [the source teacher record](source_teacher.json).

## Cached-teacher readouts

These seed-42 experiments reused the two training-fitted checkpoints to screen their complementary features. Full from-scratch notebook runs appear in the main table when available.

| Branch | Ordinary errors | Whole-set errors | Accuracy | Raw / calibrated whole-set NLL |
|---|---:|---:|---:|---|
| [native](fusion_screen.json) | 179 | 578 | 87.1556% | 0.347032 / 0.341074 |
| [native_feature](fusion_screen.json) | 177 | 567 | 87.4000% | 0.346457 / 0.340630 |
| [polar](fusion_screen.json) | 156 | 550 | 87.7778% | 0.339617 / 0.331326 |
| [polar_feature](fusion_screen.json) | 157 | 546 | 87.8667% | 0.339508 / 0.331397 |
| [bottleneck_soft](bottleneck_screen.json) | 150 | 546 | 87.8667% | 0.338072 / 0.332165 |
| [bottleneck_hard](bottleneck_screen.json) | 155 | 543 | 87.9333% | 0.338368 / 0.336621 |
| [width40_hidden32](pair_pruning.json) | 169 | 556 | 87.6444% | 0.344369 / 0.332740 |
| [width44_hidden32](pair_pruning.json) | 169 | 554 | 87.6889% | 0.342896 / 0.331265 |
| [width44_hidden40](pair_pruning.json) | 170 | 554 | 87.6889% | 0.342450 / 0.331021 |
| [width48_hidden24](pair_pruning.json) | 166 | 553 | 87.7111% | 0.344192 / 0.332513 |
| [companion](companion_screen.json) | 159 | 551 | 87.7556% | 0.337574 / 0.332762 |
| [attention](attention_screen.json) | 153 | 534 | 88.1333% | 0.336497 / 0.331489 |
| [refinement](refinement_screen.json) | 149 | 531 | 88.2000% | 0.336065 / 0.331084 |
| [pairs](pairs_screen.json) | 152 | 533 | 88.1556% | 0.335785 / 0.332486 |
The sharpness-aware optimizer applies the gradients from a second evaluation at perturbed weights. Its Keras epoch logger emitted zero for the training loss. The reported validation accuracy and likelihood for this recipe come from a separate checkpoint evaluation. Its displayed training-loss history cannot support convergence comparisons.

The checked sharpness-aware run applied both gradient passes to the exported backbone and used perturbation radius 0.01. Directly measured training cross-entropy fell from 1.8809 to 0.6545. The maximum absolute change in a stem weight was 0.8747. [Measured training history](polar_sam_checked_s42_history.json)
