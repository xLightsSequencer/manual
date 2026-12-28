# Window Frame Model

### Window Frame Model

![Window Frame model over a window in a house photo](../../../.gitbook/assets/base648543fa503852717f.png)

This model is used to represent window frames and door outlines. Click the **Window Frame** button on the Layout tab and drag in the preview to draw one.

The **# Lights Top** is the number of lights across the top of the window frame. The **# Lights Left/Right** is the number of lights per side. xLights will assume the sides are the same length and use this number for both sides. The **# Lights Bottom** is the number of lights across the bottom. This can be set to zero for door frames. **Direction** specifies the wiring direction. **Starting Location** is the location of the first node.

![Property list of a Window Frame model with 16 lights on top, 50 per side and 16 at the bottom](../../../.gitbook/assets/layout-window-frame-settings.png)

A Window Frame is always one string, so it has a single **Start Channel** row and no **Indiv Start Chans**.

{% hint style="info" %}
**iPad:** in **Tools > Edit Layout...**, tap the **+** button, choose **Window Frame** and tap where it should go. The rows are called **Top Nodes**, **Side Nodes** (at least 1) and **Bottom Nodes**. **Rotation** is the wiring direction: 0 is clockwise, 1 is counterclockwise. There is no **Starting Location** row; a new frame starts at the bottom left. To start at another corner, change it on a desktop computer. See [Layout Editor on the iPad](../../chapter-seven-ipad/layout-editor.md).
{% endhint %}

{% hint style="warning" %}
Double check the node layout and wiring view to verify your Window Frame definition matches your model. Depending on the number of lights per side and the Direction/Starting Location the wiring can change.
{% endhint %}

## Model Settings

![Starting Location list of a Window Frame model with its four corners](../../../.gitbook/assets/layout-window-frame-starting-location.png)

| **Options/Setting** | **Description** |
| --- | --- |
| **# Lights Top** | Number of lights across the top of the frame (0 to 1000, default 16). |
| **# Lights Left/Right** | Number of lights per side. xLights assumes both sides are the same length and uses this value for both the left and right sides (0 to 1000, default 50). |
| **# Lights Bottom** | Number of lights across the bottom of the frame. Set to 0 for a door frame (0 to 1000, default 16). |
| **Starting Location** | Corner where the first node is located: **Top Left**, **Top Right**, **Bottom Left** (default) or **Bottom Right**. |
| **Direction** | Wiring direction around the frame: **Clockwise** (default) or **Counter Clockwise**. |

The rows below these are the same for all models. See [Model Settings](model-attribute/README.md).
