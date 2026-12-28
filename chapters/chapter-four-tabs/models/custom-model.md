# Custom Model

## **Custom Model Creation**

xLights enables you to define models that do not fit into the concept of predesigned common shapes. For example, a snowman outline, reindeer outline, a singing face, etc.

You don't always have to draw the model yourself:

* Many vendors offer ready-made models of their props. See [Download/Import Models](../download-import-models.md).
* If you have a model file, see [Import Custom Model](custom-model.md#import-custom-model) below.
* **Tools > Generate Custom Model** finds the pixels with a camera, or in a video or photo of the prop. See [Generate Custom Model](../../chapter-five-menus/tools/generate-custom-model.md).
* If your prop is wired in another order than the model you have, **Tools > Remap Custom Model** moves its faces, states and submodels to your wiring. See [Tools](../../chapter-five-menus/tools/README.md).

To draw the model yourself:

1. On the Layout tab, click the **Custom** button above the preview (its tooltip is "Create new Custom").
2. Drag in the preview to draw a box. **Esc** cancels. Note that there won't be anything displayed in the box as the custom model layout has not yet been defined.
3. A new model with the name ‘Custom’ or similar is created. You can rename it to something more suitable.
4. Click the **Model Data** row, then the **...** button at its right end, to open the Custom Model window.

{% hint style="info" %}
**iPad:** the grid editor is different. See [Custom Models on the iPad](custom-model.md#custom-models-on-the-ipad) below.
{% endhint %}

![Layout tab with a new Custom model: the Custom button, the empty box, the Name row and the button in the Model Data row are marked](<../../../.gitbook/assets/layout-custom-model-new.png>)

A custom model grid will be displayed in which you enter numbers in the grid representing the nodes/channels in your model. The settings are in the column on the left, the grid is at the top right, and a live preview of the model is below it.

![Custom Model window with an empty grid of 5 by 5 cells](<../../../.gitbook/assets/layout-custom-model-window.png>)

Change the width and height values to increase the size of the grid to fit the layout.

{% hint style="info" %}
**Depth (layers)** is used to make a 3D custom model. See [3D Models with Layers](custom-model.md#3d-models-with-layers) below.
{% endhint %}

### The Controls

| Control | What it does |
| --- | --- |
| **Width**, **Height** | Size of the grid in cells (1 to 1000 each). A new model has 5 x 5. |
| **Depth (layers)** | Number of layers for a 3D model (1 to 100). Each layer has its own tab above the grid. |
| Cut, Copy, Paste buttons | Work on the selected cells. You can also use **Ctrl+X**, **Ctrl+C** and **Ctrl+V** (**Cmd** instead of **Ctrl** on a Mac). |
| **Zoom - +** | Makes the cells smaller or larger. |
| **More Commands...** | Opens the same menu as a right-click in the grid. |
| **Import From Twinkly...** | Finds Twinkly controllers on your network and fills the grid with the light positions stored in the one you choose. What was in the grid is replaced. |
| **Highlight duplicate nodes** | Marks the cells in yellow whose node number is used more than once. |
| **Number cells on click** | Each cell you click gets the number in **Next node**. |
| **Count up after each click** | Raises **Next node** by one after each click. |
| **Next node** | The number for the next click (1 to 9999999). It and **Count up after each click** can only be changed while **Number cells on click** is on. |
| **Background Image** | A picture to show behind the grid. See [Custom Model Creation Using A Background Image](custom-model.md#custom-model-creation-using-a-background-image) below. |
| **Show wiring in the preview** | Draws the wiring order in the preview below the grid. |
| **Output to lights** | Lights the node of the selected cell on the real prop. Use it to check that the numbers match your wiring. The controller must be set up and connected. |
| **Wiring View...** | Opens a drawing of the wiring. |

### The Grid Menu

Right-click in the grid, or click **More Commands...**, for the commands that change many cells at once.

![Right-click menu of the custom model grid](<../../../.gitbook/assets/layout-custom-model-menu.png>)

| Command | What it does |
| --- | --- |
| **Cut**, **Copy**, **Paste** | Work on the cells you selected by dragging. |
| **Clear Cells** | Empties the selected cells. |
| **Find Node...** | Goes to the cell with the node number you enter. **Ctrl+F** (**Cmd+F** on a Mac) does the same. |
| **Find Last Node** | Goes to the highest node number. |
| **Horizontal Flip**, **Vertical Flip** | Mirrors the whole model left to right or top to bottom. **Horizontal Flip Selected** and **Vertical Flip Selected** appear when cells are selected, and mirror only those. |
| **Rotate 90 Degrees** | Turns the model clockwise. |
| **Rotate by Angle...** | Turns the model by any angle from -180 to 180 degrees. The grid is made larger so that everything fits. |
| **Reverse** | Numbers the nodes in the opposite order: the last becomes the first. xLights asks whether to reverse the submodels too. |
| **Shift** | Adds a number to all node numbers. Numbers that go past the last node start again at 1, so this moves the start of the string. |
| **Shift Selected** | Adds a number to the selected cells only, without starting again at 1. |
| **Insert Prior** | Makes a gap in the numbering before the node you clicked, for a pixel you missed. |
| **Compress** | Closes gaps in the numbering. |
| **Trim Unused Space** | Removes empty rows and columns around the model. |
| **Shrink Space - Max 10%**, **50%**, **99%** | Makes the grid smaller, by at most that much, by moving the nodes closer together. A smaller grid renders faster. |
| **Expand to use Space** | Spreads the nodes out over the whole grid. |
| **Convert to Single Node** | Gives every cell in use the number 1, for a prop that lights up as a whole. |
| **Create SubModel From Layer**, **Create Minimal SubModel From Layer** | (More than one layer) Makes a submodel of this layer, or of all layers with the **All Layers** commands. The minimal ones leave out the empty rows and columns around the nodes. |
| **Copy Layer Forward 1**, **Copy Layer Forward All** | (More than one layer) Copies the selected cells to the same place on the next layer, or on all the layers after this one. **Copy Layer Backward 1** and **Copy Layer Backward All** do the same for the layers before it. Press **Ctrl+A** (**Cmd+A** on a Mac) first to copy the whole layer. |
| **Number Selected** | Numbers the selected cells back and forth, starting with **Next node**. **Horizontal** goes row by row from the bottom up, **Vertical** goes column by column from the left. |

With more than one layer you can also right-click the heading of a row or a column to make a submodel of that row or column, or of all of them.

### Example: a Candy Cane

For example, to model a custom candy cane with 12 nodes, you could have a grid 4 columns wide and 10 rows high. Place the numbers 1-9 up the right hand side, 10 and 11 in the middle cells in the top row and 12 would go in column A row 2. This is shown below.

{% hint style="warning" %}
There is no general undo in this window. Only while **Number cells on click** and **Count up after each click** are on does **Ctrl+Z** (**Cmd+Z** on a Mac) take back the last number you placed. If you mess up your model, click **Cancel**. xLights asks whether to discard your changes. Click **Discard**, and the grid goes back to how it was. Submodels that you created or reversed in this window are not put back.
{% endhint %}

![Custom Model window with a candy cane of 12 nodes on a grid 4 wide and 10 high](<../../../.gitbook/assets/layout-custom-model-candy-cane.png>)

Click the **Wiring View...** button to open a window which will display the nodes and wires as they would be installed in the actual model, based on the layout entered in the grid. Note that the wiring view is shown from the rear (back side of the model) below. This is the view as if the pixels are being pushed in from the backside.

At the top you can switch **View from** between **Rear** and **Front**, **Rotate** the drawing, show it in **3D (drag to rotate)** and change the **Text size**. At the bottom are the **Colors** (**Dark**, **Gray** or **Light**), **Export...** to save the drawing as a picture, and **Print...**. Scroll to zoom, and double-click to see the whole drawing again. From the Custom Model window this works only for a model with one layer.

![Wiring window of the candy cane seen from the rear, with nodes 1 to 12 joined by wires](<../../../.gitbook/assets/layout-custom-model-candy-cane-wiring.png>)

The following image is an example of a Singing Face custom model on a 50 by 50 grid. It has eight channels, so the same number is used in all cells that light up together.

![Custom Model window with a singing face made of the numbers 1 to 8 on a 50 by 50 grid](<../../../.gitbook/assets/layout-custom-model-singing-face.png>)

### Erasing, Zooming and Copying

To erase a number, select the cell and press **Ctrl+X** (**Cmd+X** on a Mac), or double-click the cell, delete the number and press **Enter**. The **Delete** key by itself removes only the first digit.

You can erase multiple cells by drawing a box around them, then right-clicking and choosing **Clear Cells**.

Use the **-** and **+** buttons next to **Zoom** to zoom out and in. To move around in a large grid, drag with the middle mouse button, or hold **Shift** and turn the mouse wheel to go sideways.

To copy a custom model generated in Excel, copy the cells in Excel, select Column A, Row 1 in the custom model grid, and then click on the paste icon. ![Paste button](<../../../.gitbook/assets/layout-custom-model-paste-button.png>) Make the grid large enough first: cells that don't fit are left out.

Click OK to save the model.

### 3D Models with Layers

Set **Depth (layers)** to more than 1 to give the model depth. Each layer has a numbered tab. Layer 1 is the front, and the last layer is the back. A cell with a red tint has a node in the same place on the layer in front of it, a blue tint means on the layer behind it, and green means both.

| Key | What it does |
| --- | --- |
| **Ctrl** (**Cmd** on a Mac) + mouse wheel | Goes to the previous or next layer. |
| **F4** | Moves the number in the selected cell to the layer in front (the tab to the left). You stay on this layer. |
| **F5** | Moves it to the layer behind (the tab to the right). You stay on this layer. |
| **F7** | Moves it to the layer in front and goes there too. |
| **F8** | Moves it to the layer behind and goes there too. |

A number is moved only if the same cell on the other layer is empty. On a Mac you may have to hold **fn** for the F keys.

## Custom Model Creation Using A Background Image

From the Layout screen, create a custom model as described above. Click on the ... button at the far right of the Background Image row. A window will open to prompt for the location of an image file. Browse to and select the image.

![Custom model settings with the Background Image row selected and its button at the right end](<../../../.gitbook/assets/layout-custom-model-background-row.png>)

Alternatively, open the Custom Model window from the **Model Data** row and choose the file under the heading **Background Image**.

![Background Image controls in the Custom Model window: file, Show image, Fade image and the buttons that move the image](<../../../.gitbook/assets/layout-custom-model-background-controls.png>)

Click on the Model Data attribute. This will open up a window with the image in the background which will fill the grid size. Adjust the size of the grid by increasing the width and height values. Click on the **+** and **-** buttons to zoom in and out of the grid.

![Custom Model window opened from the marked Model Data button, with a snowman picture behind a 5 by 5 grid](<../../../.gitbook/assets/layout-custom-model-background-image.png>)

Use the **Fade image** slider to make the image fainter, so that it is just visible. This will enable you to more easily see the numbers on the image and around the outline. At the left end the image is fully visible, at the right end it is gone. Untick **Show image** to hide it.

If the image doesn't line up with the cells, move it with the arrow buttons, a quarter of a cell at a time. **Reset** puts it back. The position is only for this editing session and is not saved.

You can then start typing the numbers in the positions that the pixels would be located. In this example, it would be around the edges of the snowman and hat.

![Snowman picture faded behind a 25 by 25 grid, with nodes 1 to 4 placed along the hat](<../../../.gitbook/assets/layout-custom-model-background-numbered.png>)

Instead of typing, you can click. Tick **Number cells on click**, and each cell you click gets the number shown in **Next node**.

![Number cells on click is ticked and Next node is 2: one group of cells holds the number 1, another the number 2](<../../../.gitbook/assets/layout-custom-model-number-on-click.png>)

If **Count up after each click** is ticked as well, the number goes up by one after each click. This is what you want for smart strings of pixels.

{% hint style="info" %}
**Next node** can be changed at any time to control what number is used. This is useful if a cell is accidentally selected.
{% endhint %}

Click on OK to return to the layout screen at any time to view the Custom Model that has been created.

To edit the custom model, select the Model Data the same as was done with the initial setup. This can be done at any time to edit the model.

{% hint style="success" %}
Run **Tools > Check Sequence** to find mistakes in custom models. It reports missing node numbers, models without nodes, numbers that look like accidental duplicates, and very large grids that are mostly empty and slow down rendering.
{% endhint %}

## Displaying the Image in the Layout

A custom model can optionally keep its image visible in the Layout and House Preview, not just while editing the grid. This is handy for props such as cut-outs or wire-frames where seeing the underlying artwork helps you place the model.

| **Options/Setting** | **Description** |
| --- | --- |
| **Background Image** | The picture file: PNG, BMP, JPG/JPEG or GIF. A WebP picture can be chosen but doesn't show in the layout. |
| **Background Image Scale %** | How large the image is drawn relative to the model bounds (10 to 500, default 100 = fit the model). |
| **Background Image Brightness %** | How bright the image appears (0 to 100, default 20). 0 = black, 100 = full brightness. |
| **Background Image Transparency %** | How see-through the image is (0 to 100, default 0). Increase it so that props behind the image show through. At 100 the image is not shown. |

## Strings and Start Channels

The number of physical **# Strings** on a custom model is configurable (1 to 100), for big props that are split across several controller ports.

With more than one string, **Start Nodes** appears below **# Strings**, with one row per string. Enter the node number each string starts with. One string must start at node 1, and no two strings can start at the same node. **Tools > Check Sequence** reports mistakes here.

Custom models also support **Indiv Start Chans**, letting each string be assigned its own start channel rather than running sequentially from the model's start channel. This is useful when the strings of a single model connect to different ports or controllers. It can only be changed while **Controller** is set to **Use Start Channel**. If the model is assigned to a controller, xLights works out the start channels for you.

The Wiring View shows a **Total Nodes** count at its top left so you can confirm the model has the expected number of nodes.

The other rows are the same for every model. See [Model Settings](model-attribute/README.md).

## Custom Models on the iPad

Open **Tools > Edit Layout...**, tap the **+** button, choose **Custom** and tap where the model goes. Then tap **Edit Grid...** in the **Model Data** row of the model's settings.

* **W**, **H** and **D** set the width, height (up to 500 each) and depth (up to 50). With more than one layer, **Layer** chooses the one you edit.
* Tap an empty cell to place the next pixel. Drag a pixel to move it.
* Tap a pixel to select it. **Renumber** changes its number, and the pixel that had that number gets the old one. **Delete** removes it. **Distribute** adds evenly spaced pixels between it and the next one.
* **Clear All** empties the grid. It appears when no cell is selected.
* Pinch to zoom, or use the slider. Turn on the hand button to move the grid with one finger.
* **Save** keeps your changes, **Cancel** drops them.

Flipping, rotating, shrinking, the Twinkly import and **Output to lights** are only in the desktop version. The image settings are called **Background Scale %** and **Background Brightness %**, and the transparency can't be changed on the iPad.

**Map from lights...**, at the end of the list of model types, builds the model with the iPad camera. The lights must be connected to an FPP that the iPad can reach over the network. See [Generate Custom Model](../../chapter-five-menus/tools/generate-custom-model.md).

## **Export Custom Model**

A custom model can be exported so that it can be shared with others, used in different layout, or for adding additional copies of the model to this layout.

{% tabs %}
{% tab title="Windows" %}

Right-click the model on the Layout tab and choose **Export xLights Model**. If several models are selected, they are all saved in one file.

{% endtab %}

{% tab title="Mac" %}

Right-click (or Control-click) the model on the Layout tab and choose **Export xLights Model**. If several models are selected, they are all saved in one file.

{% endtab %}

{% tab title="iPad" %}

In **Tools > Edit Layout...**, touch and hold the model in the model list and choose **Export as .xmodel...**.

{% endtab %}

{% tab title="Linux" %}

Right-click the model on the Layout tab and choose **Export xLights Model**. If several models are selected, they are all saved in one file.

{% endtab %}
{% endtabs %}

![Right-click menu of a custom model on the Layout tab, with Export xLights Model marked](<../../../.gitbook/assets/layout-custom-model-right-click-menu.png>)

You will be prompted to specify a location and filename. Enter the filename and click on Save. Note that the xLights custom models use a ".xmodel" file extension.

![Bottom of the save window, with the file name and the type Custom Model files (*.xmodel)](<../../../.gitbook/assets/layout-custom-model-export-file.png>)

The export includes the faces, states, submodels and model groups, and the pictures that the model uses, so these don’t need to be redefined when imported.

## Import Custom Model

This function enables you to create a custom model from a previously exported custom model file (xmodel). This can be previously created by you or shared from another user or vendor. LOR prop files (.lff, .lpf) and GDTF fixture files (.gdtf) can be imported too.

{% tabs %}
{% tab title="Windows" %}

1. On the Layout tab, click the **Import Custom** button above the preview (its tooltip is "Import a model from a file").
2. Drag a box in the preview where the new model is to be located.
3. Choose the model file. For a file that isn't an .xmodel, change the file type in the window first.

{% endtab %}

{% tab title="Mac" %}

1. On the Layout tab, click the **Import Custom** button above the preview (its tooltip is "Import a model from a file").
2. Drag a box in the preview where the new model is to be located.
3. Choose the model file. For a file that isn't an .xmodel, change the file type in the window first.

{% endtab %}

{% tab title="iPad" %}

1. In **Tools > Edit Layout...**, tap the import button (an arrow pointing into a box), the first one below the **+** button.
2. Choose the model file.
3. Tap where the new model is to be located.

{% endtab %}

{% tab title="Linux" %}

1. On the Layout tab, click the **Import Custom** button above the preview (its tooltip is "Import a model from a file").
2. Drag a box in the preview where the new model is to be located.
3. Choose the model file. For a file that isn't an .xmodel, change the file type in the window first.

{% endtab %}
{% endtabs %}

![Layout tab with the Import Custom button above the preview marked](<../../../.gitbook/assets/layout-custom-model-import.png>)

A model will be created using information from the file. The model name or other attributes can be edited as needed.

![Layout tab with the imported singing face selected, its name and the model marked](<../../../.gitbook/assets/layout-custom-model-imported.png>)

The model will be located at the point selected, and can be resized or moved using the blue connectors similar to any other model.
