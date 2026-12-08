# Exported W32 architecture

The seed-42 Keras checkpoint implements **circular log-polar CNN with fresh deformations and power Mixup**. Its spectral input has shape 32 × 32 × 1 and the output contains one raw score for each class in a, b, c, d, e, f, g, h, k order.

The fixed chart samples 20 radii from 0 to 16 frequency bins, with shorter intervals near the zero-frequency center. Each radius has 32 orientations over a half turn. Bilinear interpolation uses four neighboring frequency bins. The channels carry measured intensity x, a second contrast view expm1(5x)/expm1(5), relative radius and the cosine and sine of twice the angle. The physical power calculations and source reconstructions use the assumed factor of six. The polar representation lets a local convolution detect radial and angular patterns while retaining the class-defining orientation.

The exported chart repeats 12 angles on either side, giving a 20 × 56 array. The convolution stack processes this angular context directly. Cropping the margins before pooled feature extraction recovers the circular boundary condition used in training.

Training uses 110 epochs of AdamW, a cosine learning-rate schedule and an average of the last seven weight states. Each ordinary training image has a compact, nonnegative source estimate. Slight source deformations produce a new Fourier magnitude. Adding the original reconstruction residual preserves the measured spectrum when the deformation is the identity. For a chosen pair, the model decompresses the magnitudes, mixes their squared values, takes the square root and reapplies compression. The labels use the same mixing fraction. Strong streaks receive uniform targets and are paired within their regime. Source reconstruction, mixing and deformation run only during training.

| Layer | Operation and configuration | Inputs | Learned array elements |
|---|---|---|---:|
| input_layer_1 | InputLayer  | Image | 0 |
| spectral_views | SpectralViews view=cylinder_fast | input_layer_1 | 0 |
| stem_conv | Conv2D filters=32 kernel_size=[3, 3] strides=[1, 1] activation=linear | spectral_views | 1,472 |
| stem_relu | ReLU  | stem_conv | 0 |
| detail_conv | Conv2D filters=32 kernel_size=[3, 3] strides=[1, 1] activation=linear | stem_relu | 9,248 |
| detail_relu | ReLU  | detail_conv | 0 |
| max_pooling2d | MaxPooling2D strides=[2, 2] pool_size=[2, 2] | detail_relu | 0 |
| local_conv | Conv2D filters=64 kernel_size=[3, 3] strides=[1, 1] activation=linear | max_pooling2d | 18,496 |
| local_relu | ReLU  | local_conv | 0 |
| context_conv | Conv2D filters=64 kernel_size=[3, 3] strides=[1, 1] activation=linear | local_relu | 36,928 |
| context_relu | ReLU  | context_conv | 0 |
| max_pooling2d_1 | MaxPooling2D strides=[2, 2] pool_size=[2, 2] | context_relu | 0 |
| global_conv | Conv2D filters=96 kernel_size=[3, 3] strides=[1, 1] activation=linear | max_pooling2d_1 | 55,392 |
| global_relu | ReLU  | global_conv | 0 |
| cropping2d | Cropping2D cropping=[[0, 0], [3, 3]] | global_relu | 0 |
| average_pooling2d | AveragePooling2D strides=[2, 4] pool_size=[2, 4] | cropping2d | 0 |
| flatten | Flatten  | average_pooling2d | 0 |
| position_head | Dense units=112 activation=relu | flatten | 43,120 |
| logits | Dense units=9 activation=linear | position_head | 1,017 |

The archive contains 165,673 layer-weight elements. Keras reports 165,673 trainable parameters. The graph uses float32. The seed-specific notebooks define the training graph, optimizer and inference path. [Notebook and checkpoint checks](comparison.md)
