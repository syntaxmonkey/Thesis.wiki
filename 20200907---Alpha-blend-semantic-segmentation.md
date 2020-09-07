# Alpha blend 

We will attempt to perform semantic segmentation of the original image.  The Semantic segmentation will be alpha blended with the original image for SLIC segmentation.

# Semantic Segmentation 

## Implementation 1: https://towardsdatascience.com/image-segmentation-with-six-lines-0f-code-acb870a462e8

1. Install pixellib: _pip install pixellib_
Had to go through a re-install of Python.  Now running on python version 3.8.

### Have the sample segmentation code running.

The baseline version of the code runs against the model _deeplabv3_xception_tf_dim_ordering_tf_kernels.h5_.  This can be downloaded here: https://github.com/ayoolaolafenwa/PixelLib/releases/download/1.1/deeplabv3_xception_tf_dim_ordering_tf_kernels.h5
This seems to have a very limited number of classes.


### Additional segmentation model

Seems to perform better: https://morioh.com/p/b04406d57772

Model download: https://github.com/ayoolaolafenwa/PixelLib/releases/download/1.3/deeplabv3_xception65_ade20k.h5



## Pebble mosaic

https://link.springer.com/article/10.1007/s41095-019-0129-0