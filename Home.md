Welcome to the qimview wiki!

qimview is a Python Qt-based library that contains several classes to display images.
The _ImageViewer_ class is a base class for several flavors of image viewer: 
* full Qt-based: QtImageViewer
* Qt and OpenGL based: GLImageViewer and GLImageViewerShaders which both inherit from a base class GLImageViewerBase

The viewer offer several filters, which can be controlled from the GUI with a slider:
* black level
* white level
* gamma
* G/R (white balance control)
* G/B (white balance control)

To compare and display a set of images, the class _MultiView_ combines several instances of _ImageViewer_ with the ability to select which ones are displayed, to switch rapidly between images, to display a difference image or an overlay with a slider between two images.

[[Installation]]

[[Keyboard and mouse events]]