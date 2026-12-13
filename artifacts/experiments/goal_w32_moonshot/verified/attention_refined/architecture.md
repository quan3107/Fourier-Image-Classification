# Exported W32 architecture

The seed-42 Keras checkpoint implements **late polar filters and pooling weights refined on two independent source deformation banks**. Its spectral input has shape 32 × 32 × 1 and the output contains one raw score for each class in a, b, c, d, e, f, g, h, k order.

The fixed chart samples 20 radii from 0 to 16 frequency bins, with shorter intervals near the zero-frequency center. Each radius has 32 orientations over a half turn. Bilinear interpolation uses four neighboring frequency bins. The channels carry measured intensity x, a second contrast view expm1(5x)/expm1(5), relative radius and the cosine and sine of twice the angle. The physical power calculations and source reconstructions use the assumed factor of six. The polar representation lets a local convolution detect radial and angular patterns while retaining the class-defining orientation.

The exported chart repeats 12 angles on either side, giving a 20 × 56 array. The convolution stack processes this angular context directly. Cropping the margins before pooled feature extraction recovers the circular boundary condition used in training.

The training recipe fits a Cartesian crop teacher for 110 epochs and a polar teacher for 105 epochs from scratch. The teachers share the 21,000 frozen training rows. Small spatial deformations of compact nonnegative source estimates generate additional magnitude spectra. The Cartesian teacher mixes examples in decompressed power, and the polar teacher mixes supplied intensities. The secondary readout fits clean training rows and two additional deformed banks using the two teachers’ mean scores.

The polar feature map has five radial positions, eight angular positions and 96 channels. Eight learned score functions weight the 40 positions. Their initial spatial preferences cover two radii and four angles. Each pooling region returns 24 projected feature values, yielding 192 values that preserve where the angular and radial evidence occurs. A 64-unit rectified layer combines them with the 112 original polar features. The final nine-class readout learns the score correction. The readout is fitted on training-only Cartesian and polar teacher predictions and training labels.

After fitting the pooling readout, the last two convolutional blocks and the two dense stages train jointly for 15 low-learning-rate epochs on clean training rows and two independently seeded deformation banks. The final model averages the last four weight states.

| Layer | Operation and configuration | Inputs | Learned array elements |
|---|---|---|---:|
| input_layer_3 | InputLayer  | Image | 0 |
| spectral_views | SpectralViews view=cylinder_fast | input_layer_3 | 0 |
| stem_conv | Conv2D filters=32 kernel_size=[3, 3] strides=[1, 1] activation=linear | spectral_views | 1,472 |
| stem_relu | ReLU  | stem_conv | 0 |
| detail_conv | Conv2D filters=32 kernel_size=[3, 3] strides=[1, 1] activation=linear | stem_relu | 9,248 |
| detail_relu | ReLU  | detail_conv | 0 |
| max_pooling2d_2 | MaxPooling2D strides=[2, 2] pool_size=[2, 2] | detail_relu | 0 |
| local_conv | Conv2D filters=64 kernel_size=[3, 3] strides=[1, 1] activation=linear | max_pooling2d_2 | 18,496 |
| local_relu | ReLU  | local_conv | 0 |
| context_conv | Conv2D filters=64 kernel_size=[3, 3] strides=[1, 1] activation=linear | local_relu | 36,928 |
| context_relu | ReLU  | context_conv | 0 |
| max_pooling2d_3 | MaxPooling2D strides=[2, 2] pool_size=[2, 2] | context_relu | 0 |
| global_conv | Conv2D filters=96 kernel_size=[3, 3] strides=[1, 1] activation=linear | max_pooling2d_3 | 55,392 |
| global_relu | ReLU  | global_conv | 0 |
| cropping2d | Cropping2D cropping=[[0, 0], [3, 3]] | global_relu | 0 |
| average_pooling2d_1 | AveragePooling2D strides=[2, 4] pool_size=[2, 4] | cropping2d | 0 |
| flatten_1 | Flatten  | average_pooling2d_1 | 0 |
| position_head | Dense units=112 activation=relu | flatten_1 | 43,120 |
| polar_attention | PolarPooling  | cropping2d | 3,392 |
| pooling_context | Concatenate  | polar_attention, position_head | 0 |
| attention_features | Dense units=64 activation=relu | pooling_context | 19,520 |
| attention_join | Concatenate  | position_head, attention_features | 0 |
| attention_scores | Dense units=9 activation=linear | attention_join | 1,593 |

The archive contains 189,161 layer-weight elements. Keras reports 189,161 trainable parameters. The graph uses float32. The seed-specific notebooks define the training graph, optimizer and inference path. [Notebook and checkpoint checks](comparison.md)
