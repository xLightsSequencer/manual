# Star Model

### **Star Model**

![Star model on a brick wall](../../../.gitbook/assets/base64c02c6a42b803fac0.png)

Click the **Star** button on the Layout tab and drag in the preview to draw a star.

{% hint style="info" %}
**iPad:** in **Tools > Edit Layout...**, tap the **+** button, choose **Star** and tap where it should go. See [Layout Editor on the iPad](../../chapter-seven-ipad/layout-editor.md).
{% endhint %}

The **# Strings** is normally set to 1 and the **Nodes/String** denotes the total number of nodes on the string. The **# Points** describes the points of the star and the **Starting Location** indicates where the first node is and in which direction it progresses.

![Property list of a Star model with 90 nodes, 5 points and 3 layers](../../../.gitbook/assets/layout-star-settings.png)

**Outer to Inner Ratio** describes the "wideness" of the star points. A higher number makes the points longer and thinner.

The **Layers** value is the number of concentric stars, one inside the other. With two or more layers there is a node count for each layer.

![Layers expanded: Inside 20, Layer 2 30 and Outside 40](<../../../.gitbook/assets/image (831).png>)

With one string, xLights sets **Nodes/String** to the sum of the layers for you. With more than one string, make sure that the layers add up to the number of nodes in the whole model.

Change the number in **Layers**, then open the row to enter the node count of each layer. Right-click a layer and choose **Insert** or **Delete** to add or remove one at that place.

{% hint style="info" %}
**iPad:** tap the pencil button next to **Layer Sizes**. **Layer 1** is the inside layer. Change the node counts, tap **Add layer** for another layer or swipe a layer to the left to delete it. Tap **Save**.
{% endhint %}

## Model Settings

![Starting Location list of a Star model with its twelve choices](../../../.gitbook/assets/layout-star-starting-location.png)

| **Options/Setting** | **Description** |
| --- | --- |
| **# Strings** | Number of strings making up the model, typically the number of connections from the prop to your controller. Normally set to 1 (1 to 640, default 1). |
| **Nodes/String** | Total number of nodes per string (1 to 10000, default 50). For dumb strings (the whole string is one color) this is labelled **Lights/String**. |
| **# Points** | Number of points on the star (1 to 250, default 5). |
| **Starting Location** | Where the first node is and the direction the wiring progresses. The twelve choices cover **Top Ctr**, **Bottom Ctr**, **Left Bottom** and **Right Bottom**, each clockwise (**CW**) or counterclockwise (**CCW**). The center starts also have an **Inside** version, for a string that starts on the inner layer. The default is **Bottom Ctr-CW**. |
| **Layers** | Number of concentric layers in the star (1 to 100, default 1). When more than one, a node count (1 to 1000) is shown for each layer, from **Inside** to **Outside**. On the iPad this row is **Layer Sizes**. |
| **Outer to Inner Ratio** | Controls the "wideness" of the star points - the radius at the tips divided by the radius between the points (default 2.62). A value below 1 is treated as 1. On the iPad the highest value is 10. |
| **Inner Layer %** | Size of the innermost layer compared with the outside of the star, which sets the gap at the center (0 to 100). Only shown when the star has more than one layer. |

The rows below these are the same for all models. See [Model Settings](model-attribute/README.md).
