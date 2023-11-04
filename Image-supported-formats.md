Reading images is done throught the class ImageReader, which associate extensions to functions that can read these extensions and convert the images to the ViewerImage format.
Each reader is treated as a plugin.

# jpeg plugin
jpeg images, with extensions .jpg or .jpeg (case does not matter), are read by the function read_jpg that tries the following libraries:
1. TurboJpeg
2. SimpleJpg
3. OpenCV, which is the slowest

TurboJpeg and SimpleJpg have similar performances, it can depend on the OS/platform.

# OpenCV plugin

# libRaw plugin

# User custom plugin
