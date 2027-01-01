# Models

## **Models**

A model in xLights defines the entire required characteristic about a single physical element of your display. Typically it will represent a common item such as an arch, a matrix, a straight line, flood light as well as more esoteric and custom made items such as singing trees, candy canes, a snowman etc.

It defines the type of lights(RGB, Single Channel, etc), the number of channels, and other characteristics required to render the sequence data. When a model is defined, it is retained in the xLights configuration "xlights\_rgbeffects.xml" file in the show directory. It can be reused for all subsequent sequences.

{% hint style="info" %}
A model is made up of one or more strands, and each strand is made up of one or more nodes.
{% endhint %}

### Adding Models

At the top of the layout screen is a row of model buttons. If you hover the cursor on each button, the model name will be displayed. From left to right they are Arches, Candy Canes, Channel Block, Circle, Cube, Custom, DMX, Icicles, Image, Label, Matrix, Poly Line, Single Line, Sphere, Spinner, Star, Tree and Window Frame. The **DMX** button opens a menu with the kinds of DMX fixtures. For a wreath, use the Circle.

**Download** and **Import Custom**, at the end of the row, bring in models from vendors and from files. See [Download/Import Models](../download-import-models.md). **Add Object** adds an object that is not a light, such as a house model or a ruler, to the 3D view. See [Objects](../objects.md).

![Row of model buttons above the layout preview](<../../../.gitbook/assets/layout-model-buttons.png>)

{% hint style="info" %}
**iPad:** Open **Tools > Edit Layout…** and tap **+** at the right edge of the preview. Pick a type in **Choose a Type**, then tap the preview where the model should go. For a Poly Line, tap each corner and finish with **Done**. The iPad also has a MultiPoint type, but no Label.
{% endhint %}

To define a new model, click once on the button of the model that you wish to create. The button stays highlighted. Then press the left mouse button on the layout canvas, drag, and release. The model shape will appear on the canvas in yellow. At the same time, the model appears in the list on the **Models** page to the left of the canvas.

Depending on the type of model, it will either be bounded by four, three points or two points.

In this image, the Candy Canes have three points. The bottom left is green and marks the beginning of the model, the bottom right is blue and marks the end of the model and the top center is blue and is used to change the height and the angle of the canes.

![Candy Canes just drawn on the layout, with their three handles](<../../../.gitbook/assets/layout-candy-canes-drawn.png>)

If you cannot locate your model after it has been created, click on the model name in the list and the model will be highlighted.

Note that **Preview** above the canvas shows ‘Default’, indicating that the model that is being created will be assigned to and displayed on the default House Preview window.

By clicking and holding in the center of the model - you can drag the model to the required position. You can also use the three points to size the model on the layout.

When the model is aligned horizontally, a red horizontal line will be displayed.

![Candy Canes with a red line along the bottom](<../../../.gitbook/assets/base64553463e2a95197ce.png>)

When the model is aligned vertically, a blue vertical line will be displayed.

![Candy Canes turned on their side with a blue vertical line](<../../../.gitbook/assets/base64b3248eca57169d9b.png>)

In this image, the Single Line model has two points. The bottom left is green and marks the beginning of the model, the bottom right is blue and marks the end of the model. The superimposed red line indicates horizontal alignment.

![Single Line with a green square on the left and a blue square on the right](<../../../.gitbook/assets/base649c5b2715ff00d1fb.png>)

If you click the Single Line button twice, it stays on and you can draw one model after another. Draw a single line (say as part of the roof line), then draw the next line from the end of the first one, and so on. Or you can use this technique to draw multiple arches. Click on the button again or press **Esc** to stop.

{% hint style="success" %}
Both of the above examples have alternate ways of being implemented (using the Poly Line model or using the ‘# Arches’ setting of the Arches model).
{% endhint %}

On the left of the layout canvas is the list with the name of the model that has just been created, and below it the settings of the model.

![Model list with a new model selected and its settings below](<../../../.gitbook/assets/layout-model-list-and-settings.png>)

These are default values and you can then edit the values to suit your requirements - (change the name, start channel , number of nodes etc).

{% content-ref url="model-attribute/" %}
[model-attribute](model-attribute/)
{% endcontent-ref %}

Click on the **Preview** setting and change the preview if you so require. Set it to ‘Unassigned’ if the model is not to be displayed in the House Preview window.

You can collapse or expand any section of the settings.

{% hint style="info" %}
Select a model and rest the mouse on the list to see details such as its number of nodes and the controller it is connected to. xLights also warns there if the model seems to be flipped.
{% endhint %}

### Deleting Models

To delete a model, select the model on the layout canvas, press the **Delete** key and confirm. **Ctrl+X** (**Cmd+X** on a Mac) cuts it instead, so it can be pasted again. You can hold down the mouse button and drag to form a rectangle around several models and then delete them together.

![Delete Model in the right-click menu of the model list](<../../../.gitbook/assets/layout-model-delete-menu.png>)

You can also right-click on the model name in the model list and choose **Delete Model**. A locked model has to be unlocked first.

{% hint style="info" %}
**iPad:** Tap the model and then the trash button in the bar above it.
{% endhint %}

### Undo

You can also use the Undo function, **Ctrl+Z** (**Cmd+Z** on a Mac), to remove the model that has just been added or undo the last model movement. The Undo function can be repeated.

### Creating Multiple Model Instances

You can select the model on the canvas, press **Ctrl+C** to copy and then **Ctrl+V** to paste (**Cmd+C** and **Cmd+V** on a Mac). A new model instance will be created. The copy has no controller yet and is not locked. If the original is in model groups, xLights asks whether to add the copy to the same groups.

You can also click the button of the model twice, then draw one model after another on the canvas. To end the process, click the button once more or press **Esc**.

On the iPad, tap **Duplicate** in the bar that appears for the selected models.

### Rename a Model

A model can be renamed by simply changing its **Name** in the settings. On the iPad, tap the pencil beside the name.

{% hint style="info" %}
Model groups, views and the open sequence take over the new name. xLights can also keep the old name as an alias, so that sequences that are not open still find the model. **Alias When Renaming a Model** on the **Other** page of the preferences sets whether it asks (**Always Prompt**, the default), always does so or never does so.
{% endhint %}

### Aliases

Click the **...** button in the **Aliases** row of the settings to give a model other names. When you open or import a sequence that calls the model something else, xLights uses them to match it. Upper and lower case make no difference. **Delete All Aliases** in the right-click menu of the model list removes them from all models, groups and submodels.

### Modify a Model

Details of a model configuration can be amended by updating the details in the relevant section of the model definition. Save the changes.

Double-click a model on the canvas to edit its submodels, faces and states. **Double-click on Layout Opens** on the **Other** page of the preferences turns this off.

### Copy a Model

Once a model has been defined, a quick way to duplicate definitions is to select the model in the Layout window, then use **Ctrl+C** to copy it and **Ctrl+V** to paste it (**Cmd+C** and **Cmd+V** on a Mac). Save the changes.

### Overlap Checks

If **Overlap checks enabled** below the canvas is ticked, when you click on the model name in the list, it will turn yellow in the layout display. If there is a channel overlap with any other model, then the other model will turn red.

When channels are wrong or overlap, the right-click menu of the model list offers **Make Start Channel Valid**, **Make Start Channel Not Overlapping**, and the same for all models.

## Right Click Menu

Right-click a model on the canvas. The menu only shows entries that can be used for the selected model. On a Mac you can also Control-click.

![Right-click menu of a matrix on the layout preview](<../../../.gitbook/assets/layout-model-right-click-menu.png>)

{% hint style="info" %}
The Right Click Menu has some entries that don't apply to individual models and they will not be covered in this section. For aligning, moving, snapping and bulk edit see [Moving Model/Objects](../moving-model-objects.md).
{% endhint %}

{% hint style="info" %}
**iPad:** There is no right-click menu. The bar above a selected model, the settings at the side, and a long press on its name in the **Models** list have many of the same commands. **Node Layout** and **Wiring View** are under **Model Data** in the settings.
{% endhint %}

### Reset

Resets the Current Window View to the default. &#x20;

### Correct Aspect Ratio

This will resize a matrix so the nodes in the vertical and horizontal direction are equally spaced. The model must be unlocked.

### Align With Ground

In the 3D view, moves the model so that its bottom is on the ground.

### Node Layout

The node layout window is then displayed. The s1, s2, etc. represent the string numbers, the n1,n2,n3,etc represent the node count. Change the size with **Zoom** or **Fit**. **Open in Browser** shows it in your web browser, and **Print...** prints it.

![Node Layout window of a tree with 8 strings of 12 nodes](<../../../.gitbook/assets/layout-node-layout-window.png>)

### Lock

Lock a model in place to prevent it from being moved (**Ctrl+L**, or **Cmd+L** on a Mac). The model handles will appear red when a model is locked. Purple handles mean that the model comes from the base show folder.

![Locked tree with red handles](<../../../.gitbook/assets/image (479).png>)

### Unlock

Unlock a model so a model can be moved (**Ctrl+U**, or **Cmd+U** on a Mac).

### Unlink from base show folder

A model that comes from the base show folder follows the changes made there. This makes it a model of your own show, which you can change. **Promote to Base Show Folder** does the opposite: it puts your model in the base show folder.

### Wiring View

Displays a view of how to wire your model based on the model properties. It is available for most built in model types and custom models, but not for Single Line, Poly Line, Sphere, Channel Block, Image, Label, MultiPoint and DMX models.

![Wiring window of a tree, seen from the rear](<../../../.gitbook/assets/layout-wiring-window.png>)

| Option            | Description                                                                                          |
| ----------------- | ---------------------------------------------------------------------------------------------------- |
| **View from**     | **Rear** (the default) or **Front**.                                                                 |
| **Rotate**        | Turns the drawing by 90 degrees.                                                                     |
| **3D (drag to rotate)** | Shows the model in 3D.                                                              |
| **Text size**     | Makes the node numbers larger or smaller.                                                            |
| **Colors**        | **Dark**, **Gray** or **Light**. Use **Light** for printing.                                         |
| **Export...**     | Saves the drawing as a picture.                                                                      |
| **Print...**      | Prints the drawing.                                                                                  |

Use the mouse wheel to zoom, and double-click to see the whole drawing again.

{% hint style="warning" %}
By default the Wiring View is set to the **backside** or **reverse view** of the model. To switch to the front side, set **View from** to **Front**.
{% endhint %}

### Wire to Closest Controller with Open Port

Connects the model to the nearest controller that has enough free pixel ports next to each other for all strings of the model. The status bar shows the port it chose.

### Export as Custom xLights Model

Create a custom model file from a built in model type. Use only if you wire your model in a non supported format and a built in type will not work. **Export as 3D Custom xLights Model** does this for a cube, sphere or tree and keeps its depth.

### Export xLights Model

Export a model as a .xmodel file and save to the local disk. Select several models first to save them in one file. The file also holds the submodels, faces, states and groups of the models.

{% hint style="info" %}
**iPad:** Hold your finger on the model name in the **Models** list and tap **Export as .xmodel…**.
{% endhint %}

### Export Faces/States/SubModels

Copies the faces, states and submodels of this model to other models in the preview that you tick. Definitions with the same name are replaced. This cannot be undone.

### Replace Model(s) With This Model...

"Swap" existing models with a copy of another model and keep their names. Use this if you want to change a model and keep the same name. This will prevent model groups and sequences from breaking.

1. Add the new model to the layout and right-click it. Choose **Replace Model(s) With This Model...**.
2. Tick the models to replace.
3. Under **Keep from each replaced model**, choose what stays: **Start channel and controller settings** and **Position and size** are on by default, **Submodels** is off.
4. Under **Put the copy in**, choose which groups the result belongs to. The groups of the replaced model are the default.
5. Click **Replace**.

### Set

Models in a set move together when you drag one of them. Select two or more models and choose **Link as Set...**. A right-click on a model in a set gives a **Set** menu to add or remove models, rename the set or delete it. Hold **Alt** (**Option** on a Mac) while dragging to move only one model. A set with a locked model cannot be moved.

See [Linking Models into Sets](../moving-model-objects.md#linking-models-into-sets). A set only affects the layout. To put an effect on several models at once, use a [model group](../model-groups.md).
