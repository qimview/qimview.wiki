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

# Simple program

You can use the program **imview** to display a single image, like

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

