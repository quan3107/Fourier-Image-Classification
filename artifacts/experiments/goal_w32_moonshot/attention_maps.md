# Learned polar pooling on training images

Each image contributes 40 convolutional feature positions across five radial and eight angular cells. A pooling region assigns 100% of its weight over those 40 positions. We took the first 256 ordinary training examples per class and chose, for each pair, the region with the largest difference between the two mean weight maps. The table measures that difference by total variation, half the sum of absolute cell differences.

| Pair | Selected region | Total variation | Largest increase | Largest decrease |
|---|---:|---:|---:|---:|
| f / k | 2 | 0.135 | 4.29 pp | -3.26 pp |
| c / e | 1 | 0.236 | 6.02 pp | -7.67 pp |

![Training-set regional attention weights](attention_maps.png)

Each difference map subtracts the second class mean from the first. Positive cells receive a larger fraction of the regional readout on the first class. A cell pools multiple neighboring Fourier bins through preceding convolutions, and each class prediction also uses feature values and the positional readout. The maps describe the learned weighting on these training images.
