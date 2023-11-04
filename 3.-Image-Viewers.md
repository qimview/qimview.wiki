# Description

ImageViewer class is a base Python class for image visualization

Events can be caught by the ImageViewer or by the MultiView class.
The viewer can use two images (of the type ViewerImage): the input image and the reference image, allowing to display image differences and overlay.

It also features:
* histogram, cursor, and text display,
* synchronization mechanism with other viewers,
* fullscreen display
* filters

Since we are interested in comparing images at pixel level, the viewer uses nearest neighbor interpolation, so pixels are displayed as constant rectangles.

The class **ImageViewer** is a base class for the following end-user classes:
* [[QTImageViewer]](https://karlkrissian.github.io/qimview/image_viewers/qt_image_viewer.html)
* [[GLImageViewer]](https://karlkrissian.github.io/qimview/image_viewers/gl_image_viewer.html)
* [[GLImageViewerShaders]](https://karlkrissian.github.io/qimview/image_viewers/gl_image_viewer_shaders.html)

The QT class is a pure Qt implementation, whereas the GL classes inherit from QtOpenGLWidget to implement a display based on OpenGL which is able to apply most of the image filters in the case of the GLImageViewerShaders version.

# **imview** 

You can use the command line program **imview** to display a single image, like
It runs by default with the QTImageViewer, but can also run with the GLImageViewer (-gl option).

`imview image.jpg`

## Record/playback events
It has also the recording and playback feature for tests, using
* `-r file.json` to save all events in a json file and the hash of the output final image.
* `-p file.json` to play back the events from the json file and check that the final hash is the same (supposedly with the same input image).


# ImageViewer events

## Mouse events

| Event                 | Action|
| ---                   | --- |
| wheel                 | **zoom** image or **unzoom** depending on the direction |
| move + left button    | **pan**
| move + right button   | **zoom**
| doubleClick           | Set the windows as **active** |

## Keyboard events

| Key | Action|
| --- | --- |
| F11 | toggle **fullscreen** |
| b   | display **upper left** area |
| f   | display **full** image |
| a   | toggle **antialiasing** (QTImageViewer, default: on) |
| h   | toggle **histogram** |
| o   | toggle **overlay** |
| d   | toggle **image differences** |

