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

# **imview** command line program

You can use the program **imview** to display a single image, like
It runs by default with the QTImageViewer, but can also run with the GLImageViewer (-gl option).
## Record/playback events
It has also the recording and playback feature for tests, using
* `-r file.json` to save all events in a json file and the hash of the output final image.
* `-p file.json` to play back the events from the json file and check that the final hash is the same (supposedly with the same input image).


`imview image.jpg`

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

