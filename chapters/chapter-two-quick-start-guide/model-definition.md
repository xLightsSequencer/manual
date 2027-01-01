# Model Definition

## **Model Definition**

In this section, we will define a Model. The next page puts it in a Model Group. Model and Model Group definitions are persistent: they are defined once and can then be used in all your sequences.

As an example, I am creating an Arch model and will call it 'Arch 1'. The arch is about 2.5 meters (8 feet) long and as such is made up of 25 RGB pixels.

Click on the **Layout** tab, then click on the **Arches** button in the row of shapes above the preview.

![The row of model shapes above the preview with Arches highlighted](<../../.gitbook/assets/quickstart-layout-model-toolbar-arches.png>)

Then drag in the preview to draw the arch. A line of text above the preview reminds you what to do; **Esc** cancels. An image of an arch will be displayed and an Arch model called 'Arches' (the default name that is assigned to the model may be slightly different) will be created with a default set of model settings.

![Drawing an arch: click Arches, then drag in the preview](<../../.gitbook/assets/quickstart-layout-draw-arch.gif>)

{% hint style="info" %}
At the end of the row are **Download**, for ready-made models from the vendors, and **Import Custom**, for model files that you have. See [Download/Import Models](../chapter-four-tabs/download-import-models.md).
{% endhint %}

{% hint style="info" %}
**iPad:** Choose **Tools > Edit Layout…**, tap **+** on the canvas and choose **Arches**. Then tap the canvas where the model should go.
{% endhint %}

The settings of the selected model are shown below the model list. Change the model **Name** to 'Arch 1'. Press the Tab or Enter key to set the new name.

![The Name row with the text Arch 1](<../../.gitbook/assets/quickstart-layout-model-name.png>)

Change the **Nodes Per Arch** value to 25.

![The Arches settings with Nodes Per Arch set to 25](<../../.gitbook/assets/quickstart-layout-arch-nodes-per-arch.png>)

{% hint style="info" %}
You can leave the next steps out if you have not added a controller. The model then uses its **Start Channel**, and you can connect it to a controller later. Once a controller is chosen, xLights sets the start channel for you.
{% endhint %}

Set the **Controller** to "Main Controller", or whatever name you gave it on the **Controllers** page.

![The open list of the Controller row with Use Start Channel, No Controller and Main Controller](<../../.gitbook/assets/quickstart-layout-model-controller.png>)

Open **Controller Connection** and set the **Port** to 1. This is the port of the controller the model will be physically connected to.

![Controller Connection with Port set to 1](<../../.gitbook/assets/quickstart-layout-model-controller-port.png>)

The start and end channel will be automatically calculated by xLights based on the model settings and the controller settings selected. They are shown in the model list.

![The model list with the start channel, end channel and controller connection of Arch 1](<../../.gitbook/assets/quickstart-layout-model-list-channels.png>)

If you are adding a second model to the same controller port, set the **Model Chain** to determine the model order on the controller output. The row appears when the model has a controller, a port and a protocol. Click the row and then its **...** button.

![The Model Chain row of a second arch with the ... button highlighted](<../../.gitbook/assets/quickstart-layout-model-chain.png>)

In **Connect after**, choose the model that comes before this one on the wire, or **Nothing (first on the port)**. Only models on the same port are listed.

![The Model Chain window with Arch 1 selected in Connect after](<../../.gitbook/assets/quickstart-layout-model-chain-dialog.png>)

{% hint style="success" %}
You can change the model name or any settings by typing over/editing the settings field. For some settings, click in the settings field, to the right of the setting name.
{% endhint %}

{% hint style="info" %}
After changing a setting, use the Tab or Enter key to confirm the change.
{% endhint %}

Use the blue squares on the model to resize and rotate it if required. To move the model click and drag it to the desired location. The green square should be at the left side of the arch. When the arch is exactly level, a red line is displayed between the green and blue squares.

![Resizing an arch with the blue squares, leveling it and moving it](<../../.gitbook/assets/quickstart-layout-resize-model.gif>)

The **Starting Location** is the end where the first pixel is. It can be changed to the 'Blue' or 'Green' square.

![The open list of the Starting Location row with Green Square and Blue Square](<../../.gitbook/assets/quickstart-layout-arch-starting-location.png>)

Click on the **Save** button in the bar below the preview to save the work that you have done so far. This includes the Model definition and its position on the Layout. You can also press **Ctrl+S** (**Cmd+S** on a Mac) on the **Layout** tab.

![The Layout tab with an arch and the red Save button below the preview highlighted](<../../.gitbook/assets/quickstart-layout-save-button.png>)

{% hint style="info" %}
The **Save** button will appear red when unsaved changes are present, and the name of the **Layout** tab gets a dot.
{% endhint %}

For all the settings of an arch, see [Arches Model](../chapter-four-tabs/models/arches-model.md).
