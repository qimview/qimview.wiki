Reading images is done throught the class ImageReader, which associate extensions to functions that can read these extensions and convert the images to the ViewerImage format.
Each reader is treated as a plugin.

# jpeg plugin
## Extensions
This plugin is used for **_jpg_** or **_jpeg_** extensions (case does not matter)

## Description
jpeg images, , are read by the function read_jpg that tries the following libraries:
1. TurboJpeg
2. SimpleJpg
3. OpenCV, which is the slowest

TurboJpeg and SimpleJpg have similar performances, it can depend on the OS/platform.

# OpenCV plugin
## Extensions
Currently setup for the following extensions
**_bmp dib jpeg jpg jpe jp2 png webp pbm ppm pxm  pnm pfm sr ras tiff tif exr hdr pic_**

# libRaw plugin

# User custom plugin
