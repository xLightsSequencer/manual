# Pixel Editor

## **Pixel Editor (Matrix Drawing Tool)**

You can use the Matrix drawing tools to amend a picture or draw your own pictures. The drawing tools are in the **Effect Assist** window, for effects of the type [Pictures](../../effects/off/pictures.md). Click on the Pictures effect within the sequence grid and then open the Effect Assist window with **View > Windows > Effect Assist** or **Ctrl+F8** (**Cmd+F8** on a Mac), if it is not already open. You will be presented with a window similar to the following i.e. the picture of your effect is copied to a grid.

![Effect Assist window for a Pictures effect, with the picture on a grid and the color picker, drawing tools and image buttons beside it](<../../.gitbook/assets/sequencer-effect-assist-pictures.png>)

{% hint style="info" %}
**iPad:** There is no drawing grid for pictures on the iPad. Draw the picture in another app and choose the file in the Pictures effect.
{% endhint %}

{% hint style="success" %}
The Effect Assist window also helps with the [Morph](../../effects/off/morph.md) effect, where you drag the start and end lines, and with the [Sketch](../../effects/off/sketch.md) effect, where you draw the paths. On the iPad you do this in the settings of the effect.
{% endhint %}

The window has 8 color buttons. Click a button to draw with its color, and use the color picker or the number fields to change that color. The list **(Load)** fills all 8 buttons from a saved palette. The two small buttons beside it save the colors as a palette and delete a saved palette.

There are four drawing tools:

| Tool | What it does |
| --- | --- |
| Pencil | Draws with the selected color. |
| Eraser | Removes colors from the grid. |
| Eyedropper | Click a cell to pick up its color. |
| Select/Copy | Drag over an area to copy it. See [Copy / Paste](pixel-editor.md#copy-paste). |

Select the pencil tool and after selecting a color, use the left mouse button to draw and fill in the selected color or use the right mouse button to erase what has been drawn.

Below the buttons, **Current Image** shows the name of the picture, **Image Size** its size in pixels and **Model Size** the size of the grid of your model.

### New Image

Click on **New Image** to create a new image. The first time you use this function, you will be prompted for a directory to store the image files in. As an example, create an ‘image’ subdirectory within your show directory. xLights asks for this directory even though the pictures you draw are stored inside the sequence.

You will be presented with an empty grid and you can then draw/paint your effect within the grid. Click on **Save Image** and name the image. The model window will display the model just drawn. (The model won’t be updated until the picture is saved).

If the picture comes from a file that is not stored in the sequence, **Save Image** asks before it overwrites that file. Use **Save As Image** to keep the original.

### Load Image

**Load Image** opens the media window of the sequence, where you can pick a picture that the sequence already uses or add another one. You can draw on a single picture that fits in the grid of the model. If the picture is larger, make it smaller with **Resize Image** first. Animated pictures cannot be edited.

### Save As

**Save As Image** saves the picture under a new name inside the sequence. To put it in a group, type the group and the name with a slash between them, for example `snow/flake`.

### Resize Image

**Resize Image** changes the **Width (pixels)** and **Height (pixels)** of the picture. Leave **Keep proportions** ticked so that the picture does not get stretched. **Method** sets how the picture is scaled:

* **Sharp pixels (nearest)** keeps hard edges. Use it for pixel art.
* **Smooth (bilinear)** and **Smoother (bicubic)** blend the colors.
* **Average, for making smaller (box)** is made for reducing large pictures.
* **No scaling, crop or add a border** keeps the pixels as they are and cuts off or adds space around them.

### Copy / Paste

Choose the Select/Copy tool and drag over the area that you wish to copy. Press **Ctrl+C** (**Cmd+C** on a Mac) to copy it, drag the copy to the place that you wish and press **Ctrl+V** (**Cmd+V** on a Mac) to paste it. Press **Esc** to drop the copy without pasting it.

![Drawing grid with a copied area being dragged to a new place](<../../.gitbook/assets/sequencer-effect-assist-copy.png>)
