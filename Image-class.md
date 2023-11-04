The Image class used by the viewer is 
[ViewerImage](https://karlkrissian.github.io/qimview/utils/viewer_image.html#qimview.utils.viewer_image.ViewerImage)
It can deal with 2D images of RGB or Bayer types, with different pixel types

## Image format

The class [ImageFormat](https://karlkrissian.github.io/qimview/utils/viewer_image.html#qimview.utils.viewer_image.ImageFormat)
 inherits from _**IntEnum**_ and accepts the following values:
* CH_RGB  = 1
* CH_BGR  = 2
* CH_Y    = 3
* CH_RGGB = 4  # phase 0, bayer 2
* CH_GRBG = 5  # phase 1, bayer 3 
* CH_GBRG = 6  # phase 2, bayer 0
* CH_BGGR = 7  # phase 3, bayer 1 

It also stores a numpy array, a precision value, and a downscale value.