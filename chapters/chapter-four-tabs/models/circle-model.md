# Circle Model

## **Circle model**

To add a circle, click the **Circle** button above the preview on the Layout tab, then drag in the preview. **Esc** cancels. Use this model for wreaths too.

{% hint style="info" %}
**iPad:** open **Tools > Edit Layout...**, tap the **+** button, choose **Circle** and tap where the model goes. The settings are the same, except that the rings are set in the **Layer Sizes** editor.
{% endhint %}

![A circle with one ring of 50 nodes in the Layout preview](<../../../.gitbook/assets/layout-circle-preview.png>)

### # of Strings

The **# Strings** value corresponds to the physical number of strings for that model. This should match the number of controller ports you plan to use.

### Nodes/String or Lights/String

The Nodes per String or Lights per String represents the physical number of light nodes, bulbs or pixels in each string. If **# Strings** is set to 2 and **Nodes/String** is 100, the model will contain 200 total nodes.

### Center %

The Center % is used to indicate how much area the empty area of the circle occupies. Decreasing it will drop the circles inwards and increasing it will push the circles outwards.

### Layers

The Layers value is the number of concentric rings in the circle. With more than one layer, each ring gets its own node count. If the model has one string, xLights sets **Nodes/String** to the sum of the rings when you change them. With more than one string, make sure yourself that the rings add up to the number of nodes in the model.

![Layers set to 3, with 10 nodes inside, 20 in layer 2 and 20 outside](<../../../.gitbook/assets/layout-circle-layers-settings.png>)

![A circle with three rings of 10, 20 and 20 nodes in the Layout preview](<../../../.gitbook/assets/layout-circle-layers-preview.png>)

### Starting Location

By default the first pixel is at the bottom of the circle. The wiring goes clockwise around the outside ring, then around the next inner ring, and so on. The Starting Location can be changed to start at the top of the circle, on the inner ring, or to run counterclockwise if needed.

![Circle settings with 60 nodes in three rings of 20 and the start location Bottom Outer-CW](<../../../.gitbook/assets/layout-circle-settings.png>)

## Model Settings

| **Options/Setting** | **Description** |
| --- | --- |
| **# Strings** | Number of physical strings, normally one per controller port (1 to 100, default 1). |
| **Nodes/String** | Number of nodes in each string (1 to 2000, default 50). Shown as **Lights/String** when the whole string is one color or one node. |
| **Center %** | How much of the circle is taken up by the empty center area (0 to 100, default 0). Decreasing it pulls the rings inward; increasing it pushes them outward. It makes no difference with only one layer. |
| **Layers** | The number of concentric rings in the circle (1 to 100). When more than one layer is set, a node count is shown for each layer: **Inside**, **Layer 2**, **Layer 3** and so on, and **Outside** (1 to 1000 each). |
| **Starting Location** | Where wiring begins and which way it runs. Choices: **Top Outer-CCW**, **Top Outer-CW**, **Top Inner-CCW**, **Top Inner-CW**, **Bottom Outer-CCW**, **Bottom Outer-CW**, **Bottom Inner-CCW**, **Bottom Inner-CW**. The default is **Bottom Outer-CW**. |

The rows below **Starting Location** are the same for every model. See [Model Settings](model-attribute/README.md).
