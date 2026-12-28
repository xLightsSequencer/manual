# Single Line Model

### **Single Line Model**

![Vertical Single Line model on a porch pillar, green square at the top and blue square at the bottom](../../../.gitbook/assets/base64cbf708843089b5ce.png)

A Single Line is one straight line of lights, such as a gutter, a pillar or a piece of pipe. Click the **Single Line** button on the Layout tab and drag in the preview from one end to the other. The end where you start is the green square, the other end is the blue square.

{% hint style="info" %}
**iPad:** in **Tools > Edit Layout...**, tap the **+** button, choose **Single Line** and tap where it should go. Then drag its ends into place. The settings are the same. See [Layout Editor on the iPad](../../chapter-seven-ipad/layout-editor.md).
{% endhint %}

The **# Strings** is almost always set to 1.

The **Nodes/String** indicates how many nodes the string has and the **Starting Location** indicates which end is wired first, the green square or the blue square.

In this example, the Single Line model has ten nodes. The first node is at the green square.

![Property list of a Single Line model with 1 string of 10 nodes, starting at the green square](../../../.gitbook/assets/layout-single-line-settings.png)

If the line is vertical, the first node must still be the one that is connected to the controller or to the end of the previous model.

Change **Starting Location** to match that. You can, however, reverse the direction in many hardware controllers as well.

To quickly reverse the wiring direction, right-click the model on the Layout tab and choose **Swap Start/End**. This flips the start and end points so the string runs the other way without having to redraw the model. The model must be unlocked.

{% hint style="info" %}
**iPad:** select the model and tap the button with the two arrows in the bar of the selected model.
{% endhint %}

## Model Settings

![Starting Location list of a Single Line model with Green Square and Blue Square](../../../.gitbook/assets/layout-single-line-starting-location.png)

| **Options/Setting** | **Description** |
| --- | --- |
| **# Strings** | Number of strings making up the model, typically the number of connections from the prop to your controller. Usually set to 1 (1 to 100, default 1). |
| **Nodes/String** | Number of nodes on each string (the total pixels per string). For dumb strings (the whole string is one color) this is labelled **Lights/String** (1 to 10000, default 50). |
| **Lights/Node** | Number of individual lights bundled into each node (1 to 300, default 1). Not shown for dumb strings (the whole string is one color). |
| **Starting Location** | The end the wiring starts from: **Green Square** (default) or **Blue Square**. |

The rows below these are the same for all models. See [Model Settings](model-attribute/README.md).
