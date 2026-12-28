# SubModels

## Node Range SubModels

This setting allows the user to specify parts of a model to be controlled as if it were its own model. For example, you could define the horizontal and vertical sections of a window frame.

Select the model on the Layout tab and click the **...** button in its **SubModels** row. The **Model Definitions** window opens on the **SubModels** tab. Faces and states of the model are on the other tabs. **OK** keeps the changes on all three tabs, **Cancel** drops them.

![SubModels tab of a tree without submodels](<../../.gitbook/assets/layout-submodels-empty.png>)

{% hint style="info" %}
**iPad:** Open **Tools > Edit Layout…**, tap the model and open **Model Data > SubModels** in its settings. See [SubModels on the iPad](#submodels-on-the-ipad) at the end of this page.
{% endhint %}

Click **Add** to create a new submodel. Then add the nodes that will be included in the submodel, for example `1-10,15,20-25`. A range can run backwards, such as `10-1`.

![Node Ranges of a submodel with two rows, highlighted on the tree](<../../.gitbook/assets/layout-submodels-node-ranges.png>)

On the right side, the model will be displayed with the selected nodes highlighted. If the user clicks the row header (Top or Bottom), the nodes in that row are white and the nodes in the other rows are pink. If the user clicks the "Node Ranges" column header, all the nodes from all the rows are white, as in the picture. You can also drag over nodes in this picture to add them to the selected row, or hold **Shift** and drag to take them out. Tick **Output to lights** to show the selection on the real lights.

The Node Ranges 'Grid' represents the submodel's render buffer. A grid five rows high with five nodes listed per row will create a 5x5 render buffer. The **Node Count** column shows how many nodes a row has, and **Line Count** how many places it takes in the buffer.

![Five rows of five nodes make a 5x5 render buffer](<../../.gitbook/assets/layout-submodels-5x5-grid.png>)

Empty commas (,) can be used to create empty spaces in the render buffer. The example below will create a 5x5 outline with a 3x3 'hole' in the middle.

![Rows with empty commas for the hole in the middle](<../../.gitbook/assets/layout-submodels-empty-commas.png>)

{% hint style="info" %}
Press 'Tab' or 'Enter' after changing the submodel name or adding nodes to a row, so that the change is taken over.
{% endhint %}

These settings and buttons change how the rows are used:

| Option                                | Description                                                                                                                      |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **Buffer style**                      | **Default** uses the rows as typed. **Keep XY** places the nodes as they sit in the model. **Stacked Strands** lays all rows on top of each other, so an effect runs the same on every row. |
| **Vertical buffer layout**            | Rotates the underlying render buffer 90 degrees.                                                                                 |
| **Reverse Nodes**                     | Turns around the order of the nodes in every row.                                                                                |
| **Reverse Rows**                      | Turns around the order of the rows.                                                                                              |
| **Add Row**, **Delete Row**           | Adds a row or removes the selected one.                                                                                          |
| **Move Up**, **Move Down**            | Moves the selected row.                                                                                                          |
| **Reverse Row**                       | Turns around the order of the nodes in the selected row.                                                                         |
| **Sort Row**                          | Puts the nodes of the selected row in number order.                                                                              |
| **Draw Model**                        | Opens a window to draw the whole submodel. See below.                                                                            |

**Node Animation** plays the nodes one after another in the picture, to check their order. Set **Speed** (1 to 10, default 9) and **Trail** (1 to 10, default 5) and click **Play**.

To graphically select the nodes, double-click the row header or row cell and select the desired nodes. This option will only populate one row at a time.

![Select Nodes window for one row](<../../.gitbook/assets/layout-submodels-select-nodes.png>)

{% hint style="info" %}
Clear **Keep the order I select them in** to enable 'Click and Drag' mode.
{% endhint %}

## Draw Model

To draw a shape, like a cross, across the whole model click the **Draw Model** button.

![Draw Model button](<../../.gitbook/assets/layout-submodels-draw-model-button.png>)

Click and drag to select nodes. The selected nodes are highlighted. Dragging over nodes that are already selected takes them out again. Double-clicking on a node number, or pressing Space, also toggles between selected and not selected. **Select All** will select all the nodes, **Select None** will deselect all the nodes and **Invert** swaps the two.

When you edit a single row, the **Keep the order I select them in** checkbox enables a single select mode that turns off 'Click and Drag'. Use it to select the individual nodes in a specific order to be used by the underlying buffer.

![Select Nodes window with a cross being selected](<../../.gitbook/assets/layout-submodels-select-nodes-cross.png>)

The **From File...** button allows the user to select nodes based on the shape of a custom model file (.xmodel). For example, you can choose a snowflake model file to overlay it on a matrix.

Under **View**, **-** and **+** change the size of the numbers, and **Image** puts a picture behind them to trace. The picture is a drawing aid and is not saved with the model.

Hold the **Ctrl** key (**Cmd** on a Mac), highlight the cells and press **Ctrl+C** (**Cmd+C** on a Mac) to copy them. **Ctrl+V** (**Cmd+V** on a Mac) can then be used to paste the cells. This data can also be copied to and from Excel.

![The cross copied into Excel, with an x in each selected cell](<../../.gitbook/assets/image (211).png>)

Click **OK** to close the select window.

![Node ranges made from the drawn cross](<../../.gitbook/assets/layout-submodels-node-ranges-cross.png>)

## SubBuffer SubModel

![SubBuffer page of a submodel](<../../.gitbook/assets/layout-submodels-subbuffer-tab.png>)

The **SubBuffer** page allows the user to select sections of the buffer instead of the nodes. This can be used to divide mega trees/matrices into slices for singing faces or individual effects. Drag the yellow corners, or right-click for ready-made halves, thirds and quarters. A double-click selects the full buffer again.

![Left half of the buffer selected](<../../.gitbook/assets/layout-submodels-subbuffer-left-half.png>)

Click the **More...** button and select **Generate Slices** to automatically generate slices of different sizes.

![Generate Slices in the More... menu](<../../.gitbook/assets/layout-submodels-more-generate-slices.png>)

![Generate SubModels window](<../../.gitbook/assets/layout-submodels-generate-dialog.png>)

| Option              | Description                                                                                                                                                                |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Split into**      | **Vertical slices (side by side)**, **Horizontal slices (one above the other)**, a grid with 2 or 3 columns or rows, or **Ranges of nodes**, which divides the node numbers instead of the buffer. |
| **Number of parts** | How many submodels to make (at least 2, default 5). The most you can choose depends on the size of the model.                                                                                                                          |
| **Name**            | The name of the new submodels (default SubModel). The first one gets this name and the others a number after it, such as Vertical, Vertical-1 and Vertical-2.                                                                                         |

Vertical slices will create that number of vertical slices that are of equal size.

![Vertical slices of a tree](<../../.gitbook/assets/layout-submodels-vertical-slices.png>)

## Delete

Delete the currently selected submodel(s). The effects on them in the open sequence are removed as well.

![Question before the submodel Vertical-4 is deleted](<../../.gitbook/assets/layout-submodels-delete-question.png>)

{% hint style="info" %}
To select multiple submodels to delete, hold the **Shift** or **Ctrl** key (**Cmd** on a Mac).
{% endhint %}

## Copy

Copy the currently selected submodel.

## The SubModel List

Drag a submodel in the list to change its place. To find one, type part of its name in the search box below the list and press **Enter**. Press **Enter** again for the next match. Right-click the list for more:

* **Sort by Name** puts the list in alphabetical order.
* **Join** makes a new submodel from two or more selected ones, with all of their rows. **Join Single Strand** puts all nodes in one row.
* **Split** makes a new submodel from each row of the selected one. The original stays in the list.

## Action

These commands are under the **More...** button.

![More... menu](<../../.gitbook/assets/layout-submodels-more-menu.png>)

### Generate Slices

Select **Generate Slices** to automatically generate SubBuffer style submodels. See above.

### Add/Edit Aliases

Other names for the selected submodel. They are used to match it when a sequence calls it something else.

### Flip All SubModels Vertical

This will flip all the node number rows, top to bottom, bottom to top.

### Flip All SubModels Horizontial

This will flip all the node number row values, left to right, right to left.

### Shift All Nodes in All SubModels

This will add the number you enter to every node number in all submodels. A negative number shifts them down. This helps when the first pixel of a prop is in another place than in the model. **Shift All Nodes in Selected SubModel** does this for one submodel.

### Reverse All Nodes in All SubModels

This will reverse all the submodels' node numbering. 1->100, 100->1.

## Node Range Tools

Right-click the grid of node ranges for these commands.

### Symmetrize

**Symmetrize (Rotational)** adds copies of the rows of a submodel, turned around the center of the model. It is handy for the arms of a snowflake or the points of a star: enter the nodes of one arm and let xLights find the others. The copies are added as rows to the same submodel. You can choose:

* **Degree of Symmetry** – how many times the shape appears around the model (2 to 100, default 8).
* **Direction** – whether the copies are built clockwise or counter‑clockwise (the default).
* **Build Order** – whether the copies are added from top to bottom (the default) or from bottom to top.

These choices are remembered between openings, so the dialog reopens with your last‑used settings.

### Combine Strands

**Combine Strands** merges all rows of the submodel into one row.

{% hint style="info" %}
**Symmetrize (Rotational)** is only in the menu for models that can use it. It is greyed out while the submodel has no nodes. **Combine Strands** is greyed out when the submodel has only one row.
{% endhint %}

### Other Tools

| Command                                                            | What it does                                                                                              |
| ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| **Remove Duplicates**                                              | Takes out nodes that are listed more than once.                                                           |
| **Suppress Duplicates**                                            | Blanks repeated nodes, so the rows keep their length.                                                     |
| **Uniform Row Length**                                             | Makes all rows the same length by adding empty places, spread out or at the front or rear.                |
| **Pivot Rows / Columns**                                           | Turns rows into columns.                                                                                  |
| **Sort Strand Points Geometrically...**, **Geometrically Sort Points All Strands...** | Puts the nodes of one row, or of all rows, in order by their place in the model: around a center, or from the center to the outside. |
| **Expand All Strands**, **Compress All Strands**                   | Writes ranges out as single nodes, or the other way around.                                               |
| **Convert Blanks To Zeros**, **Convert Zeros To Empty**            | Changes how empty places are written.                                                                     |
| **Remove Blanks/Zeros**                                            | Takes the empty places out.                                                                               |

## Import

![Import... menu for a matrix](<../../.gitbook/assets/layout-submodels-import-menu.png>)

### Import SubModels from Model

This allows the user to 'copy' submodels from another similar model. For example, if multiple mini-trees are defined in your layout, only create the submodels on one tree and then use this option to import the submodels on all the other trees.

![List of models to import submodels from](<../../.gitbook/assets/layout-submodels-select-model-list.png>)

### Import SubModels from File

This allows the user to 'copy' submodels from an .xmodel file.

### Import SubModels from Layout

Copies submodels from a model in another show. Choose the `xlights_rgbeffects.xml` file in the other show folder, then the model.

### Import SubModels from Downloads

Copies submodels from a vendor's model in the [Download Models](download-import-models.md) window.

### Import SubModels from State or Face

Makes submodels from a state or face definition of this model that uses node ranges.

### Import Custom Model Overlay

This option will use a custom model file (.xmodel) to create submodels based on the X/Y location of the nodes. It is offered for models with a grid of nodes, such as a matrix or a tree. The height and width of the custom model file must be no larger than those of the model. If the file is smaller, you choose where to place it. This will also import the singing face and model state definitions.

![Custom model overlay on a matrix](<../../.gitbook/assets/layout-submodels-custom-model-overlay.png>)

### Import CSV as SubModel

Makes a submodel from a CSV file, such as one saved from a spreadsheet.

### Add Default SubModels

Adds the standard submodels of a model type that has them, such as some DMX models.

## Export

![Export... menu](<../../.gitbook/assets/layout-submodels-export-menu.png>)

### Export SubModels as CSV

This exports all the submodel definitions as a CSV file for viewing with Excel or other spreadsheet software.

### Export SubModel as xModel

This generates a custom model .xmodel file of the currently selected submodel.

### Export SubModels to Other Model(s)

Copies the submodels to other models that you tick.

{% hint style="warning" %}
This replaces all submodels the other models have, and cannot be undone. **Cancel** in the **Model Definitions** window does not take it back.
{% endhint %}

## SubModels on the iPad

Tap the model in **Tools > Edit Layout…** and open **Model Data > SubModels**.

* Type a name and tap **Add** for a new submodel. Tap a submodel to edit it.
* **Type** is **Ranges / Lines** for node ranges or **Sub-buffer** for a part of the buffer. **Vertical orientation** and **Buffer Style** work as on the desktop.
* Under the ranges, type a range such as `1-50` and tap **Add Line**, or tap and drag over nodes in the picture to add them to the selected line.
* **Actions** has buttons to move, delete, reverse and sort a line, to reverse all nodes or the order of the lines, and **Symmetrize** where the model allows it.
* **Generate Slices…** divides the nodes of the model into equal parts.
* **Import SubModels…** offers **From .xmodel File…**, **From CSV File…**, **From Another Model…**, **From Layout…** and **Add Default SubModels**.
* Swipe a submodel to the right for **Copy** and **Aliases**, and to the left to delete it.

Exporting submodels, the custom model overlay and the other node range tools are only on the desktop.
