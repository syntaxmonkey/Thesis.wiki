# Alpha blend 

We will attempt to perform semantic segmentation of the original image.  The Semantic segmentation will be alpha blended with the original image for SLIC segmentation.

# Semantic Segmentation 

## Implementation 1: https://towardsdatascience.com/image-segmentation-with-six-lines-0f-code-acb870a462e8

1. Install pixellib: _pip install pixellib_
Had to go through a re-install of Python.  Now running on python version 3.8.

## Have the sample segmentation code running.

The baseline version of the code runs against the model _deeplabv3_xception_tf_dim_ordering_tf_kernels.h5_.  This can be downloaded here: https://github.com/ayoolaolafenwa/PixelLib/releases/download/1.1/deeplabv3_xception_tf_dim_ordering_tf_kernels.h5
This seems to have a very limited number of classes.


### deeplabv3_xception65_ad320k.h5 performance
Seems to perform better: https://morioh.com/p/b04406d57772

Model download: https://github.com/ayoolaolafenwa/PixelLib/releases/download/1.3/deeplabv3_xception65_ade20k.h5

This semantic segmentation method performs best when it finds an object from its training categories, e.g. a horse. The segmentation create far more segments than expected.  However, if it is an object it does not recognize, it does some odd region identification.  Although not completely correct, it may still prove useful.

<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92422054-9997f200-f149-11ea-8182-78a2f80c5260.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92422093-d4018f00-f149-11ea-986d-1ec26e479439.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92426984-4a59bd80-f159-11ea-9e1b-ef68009a2904.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92427023-66f5f580-f159-11ea-90ae-2ec9da3c56e9.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92427033-6cebd680-f159-11ea-86df-06efe4d537a2.png">




### mask_rcnn_coco.h5 performance
Additional tutorial: https://www.analyticsvidhya.com/blog/2019/07/computer-vision-implementing-mask-r-cnn-image-segmentation/?utm_source=blog&utm_medium=introduction-image-segmentation-techniques-python

Model download: https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwjSntaMnNjrAhVIl3IEHe_0DV0QFjAAegQIAhAB&url=https%3A%2F%2Fgithub.com%2Fmatterport%2FMask_RCNN%2Freleases%2Fdownload%2Fv2.0%2Fmask_rcnn_coco.h5&usg=AOvVaw0nAUAmHpcXDQ6mPgV9NckR

This model only highlights the objects that it recognizes.

<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92424886-97d32c00-f153-11ea-97f0-f8cff38d683c.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92422129-fc898900-f149-11ea-942e-3f8d2da1f028.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92427560-c6a0d080-f15a-11ea-9ce3-80878b56cdd9.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92427575-cef90b80-f15a-11ea-9207-525c73b17cda.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92427592-d6b8b000-f15a-11ea-8ab0-c4a1e0467fb4.png">


## Reducing noise of semantic segmentation

The deeplabv3 semantic segmentation can produce many smaller segments.  For example, this segmentation image.
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92541653-a2092f00-f214-11ea-963e-4cacbf09f6e7.png">

Test reducing the number of regions by testing these filters:
1. Blur filter

Blur 10x10
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92542217-332cd580-f216-11ea-9f83-68a0a5f78a5a.png">

Blur 20x20
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92542363-8868e700-f216-11ea-8b2a-9af04657a340.png">


2. Bilateral filter

Bilateral(9, 75, 75)
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92544357-bc92d680-f21b-11ea-94ee-70db4732b4c8.png">

Bilateral(20, 75, 75)
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92544473-011e7200-f21c-11ea-94c1-9205138a4a26.png">

Bilateral(50, 75, 75)
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92544567-32973d80-f21c-11ea-8483-2441933e1901.png">



3. Median filter

Distance 9
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92542595-2a88cf00-f217-11ea-8221-532d605f18b2.png">

Distance 19
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92542742-95d2a100-f217-11ea-8c13-2ff75623e4db.png">

Distance 31 --> min( <image dimensions> ) / 20.
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92543416-67ee5c00-f219-11ea-8333-416ec30879dd.png">

Distance 61 --> min( <image dimensions> ) / 10.
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92543301-1fcf3980-f219-11ea-8d9a-58b145447b54.png">

Distance 121 --> min( <image dimensions> ) / 5.
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92543812-6a9d8100-f21a-11ea-9b8f-4e428725e52f.png">

Median filter with min ( <image dimensions> ) / 10 seems to work reasonably with deeplabv3.

<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92545681-a5a1b380-f21e-11ea-8e41-ec9ea2c063a1.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92545669-9f133c00-f21e-11ea-9dda-e94557aabefb.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92545444-24e2b780-f21e-11ea-98f8-2352231a4a29.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92545695-af2b1b80-f21e-11ea-995e-f1ede2568f52.png">
<img width="300" alt="image" src="https://user-images.githubusercontent.com/18120151/92545714-b94d1a00-f21e-11ea-8d87-f70f9a42cfe5.png">

## Pebble mosaic

https://link.springer.com/article/10.1007/s41095-019-0129-0