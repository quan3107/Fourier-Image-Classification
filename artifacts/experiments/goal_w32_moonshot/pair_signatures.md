# Physical differences in the hard class pairs

We selected one angular, radial and displacement descriptor per class pair using the largest absolute difference on ordinary training images, divided by the pooled within-class standard deviation. We then measured that same descriptor on ordinary validation images. Each angular band spans 22.5° and its opposite direction. Radial and angular entries give fractions of noncentral power. Displacement entries give the overlap with a shifted copy of the inferred source, divided by its zero-shift overlap.

| Pair | Training-selected descriptor | Training means | Validation means | Standardized difference, training / validation |
|---|---|---|---|---|
| f / k | Power near 90° | 0.187 / 0.160 | 0.186 / 0.159 | +0.49 / +0.51 |
| f / k | Power beyond radius 4 | 0.245 / 0.271 | 0.250 / 0.277 | -0.34 / -0.34 |
| f / k | Overlap at (6, 0) | 0.454 / 0.518 | 0.449 / 0.521 | -0.72 / -0.80 |
| f / g | Power near 22.5° | 0.133 / 0.223 | 0.139 / 0.218 | -1.04 / -0.87 |
| f / g | Power beyond radius 2 | 0.437 / 0.547 | 0.442 / 0.546 | -1.30 / -1.13 |
| f / g | Overlap at (4, 4) | 0.407 / 0.256 | 0.404 / 0.260 | +1.97 / +1.69 |
| c / e | Power near 0° | 0.329 / 0.266 | 0.330 / 0.270 | +0.73 / +0.68 |
| c / e | Power beyond radius 2 | 0.503 / 0.542 | 0.505 / 0.544 | -0.51 / -0.49 |
| c / e | Overlap at (4, 4) | 0.380 / 0.302 | 0.382 / 0.306 | +1.10 / +1.09 |

Positive values indicate a larger mean for the first class. Consistent directions across splits describe a population-level difference. The paired classification audit measures how often the individual distributions overlap in practice.

![Training and validation differences](pair_signatures.png)
