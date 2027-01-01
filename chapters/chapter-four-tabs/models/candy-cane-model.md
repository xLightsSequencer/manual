# Candy Cane Model

## **Candy Cane model**

To add candy canes, click the **Candy Canes** button above the preview on the Layout tab, then drag in the preview. **Esc** cancels.

{% hint style="info" %}
**iPad:** open **Tools > Edit Layout...**, tap the **+** button, choose **Candy Canes** and tap where the model goes. The settings are the same, but there is no **Cane Rotation** row.
{% endhint %}

The ‘# Canes’ value can be set to the number of canes that the model represents (a new model has three). Similarly you can set the nodes per cane and lights per node (normally 1). The angle of the canes can be adjusted by changing the Cane Rotation value, or by dragging the handle above the canes clockwise or counterclockwise.

![Three candy canes selected in the Layout preview, with the rotation handle above them](<../../../.gitbook/assets/layout-candy-canes-preview.png>)

Select the Reverse attribute to set the crook of the cane facing the opposite direction. Select the Sticks attribute to set the cane to be a straight line without the curved crook.

In this example, a Candy Cane model has three canes in one set. Each cane has 18 nodes in it.

![Candy Canes settings with 3 canes, 18 nodes per cane and start channel 1](<../../../.gitbook/assets/layout-candy-canes-settings.png>)

The start channel is 1. The set has 3 x 18 = 54 RGB nodes, so it uses 162 channels.

Alternate Nodes will skip every other hole to allow wiring up and down each candy cane and prevent wire splicing.

## Model Settings

| **Options/Setting** | **Description** |
| --- | --- |
| **# Canes** | Number of canes the model represents (1 to 20, default 3). |
| **Nodes Per Cane** | Number of nodes in each cane (1 to 250, default 18). Shown as **Lights Per Cane** when the whole string is one color or one node. |
| **Lights Per Node** | Number of individual lights/LEDs per node (1 to 250, default 1). Hidden when the whole string is one color or one node. |
| **Height** | Makes the canes taller or shorter (default 1, in steps of 0.1). A larger number gives taller canes. Can also be set by dragging the handle above the canes up or down. |
| **Cane Rotation** | Rotates the canes clockwise or counterclockwise (-180 to 180, default 0). Can also be set by dragging the handle above the canes. |
| **Reverse** | Sets the crook of the cane to face the opposite direction. Disabled when **Sticks** is enabled. |
| **Sticks** | Makes the cane a straight line without the curved crook. |
| **Alternate Nodes** | Skips every other hole so wiring can run up and down each cane without splicing. Disabled when the whole string is one color or one node. |
| **Starting Location** | Sets the side where the wiring starts: **Green Square** or **Blue Square**, the handles at the two ends of the model. |

The rows below **Starting Location** are the same for every model. See [Model Settings](model-attribute/README.md).
