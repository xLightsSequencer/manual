# Spinner Model

### **Spinner Model**

![Spinner with five arms over a house photo; a red box marks the center end of one arm and a green box its outer end](../../../.gitbook/assets/base648152e4bf0a45d7bc.png)

A Spinner is a set of straight arms around a center, like the spokes of a wheel. Click the **Spinner** button on the Layout tab and drag in the preview to draw one.

{% hint style="info" %}
**iPad:** in **Tools > Edit Layout...**, tap the **+** button, choose **Spinner** and tap where it should go. The settings are the same. See [Layout Editor on the iPad](../../chapter-seven-ipad/layout-editor.md).
{% endhint %}

The number of Strings is normally set to 1.

The **Arms/String** represents the number of spokes and the **Lights/Arm** represents the number of nodes on each arm.

The **Hollow %** is used to control the gap at the base (i.e. center) of the spinner model.

The **Arc** can be used to denote whether the model is a 360 degree spinner or, say, a 180 (semi-circular) spinner or anything in between.

The **Starting Location**, besides indicating which is the first channel of the model, is also used to denote how it is wired. There are six choices:

* **Center Counter Clockwise** and **Center Clockwise**: every arm is wired from the center outward.
* **End Counter Clockwise** and **End Clockwise**: every arm is wired from the outer end inward.
* **Center Alternate Counter Clockwise** and **Center Alternate Clockwise**: every arm starts at the center, uses every other node on the way out and the rest on the way back to the center.

Clockwise or counterclockwise is the order in which the arms follow each other.

![Property list of a Spinner model with 5 arms of 10 lights, wired End Counter Clockwise](../../../.gitbook/assets/layout-spinner-settings.png)

When wired from the center, the starting location must be as indicated with the red rectangle and the pixel direction is outwards on all arms.

When wired at the edge, the starting location must be as indicated with the green rectangle and the pixel direction is inwards on all arms.

Select **Zig-Zag Start** if the wiring goes inwards on one arm, outwards on the next, then inwards again and so on (or the other way round).

## Model Settings

![Starting Location list of a Spinner model with its six choices](../../../.gitbook/assets/layout-spinner-starting-location.png)

| **Options/Setting** | **Description** |
| --- | --- |
| **# Strings** | Number of strings making up the model, typically the number of connections from the prop to your controller. Normally set to 1 (1 to 640, default 1). |
| **Arms/String** | Number of arms (spokes) per string (1 to 250, default 5). |
| **Lights/Arm** | Number of nodes on each arm (0 to 200, default 10). |
| **Hollow %** | Size of the gap left open at the base (center) of the spinner (0 to 80, default 20). With 0 the arms meet in the middle. |
| **Start Angle** | Angle (in degrees) at which the first arm is positioned (-360 to 360, default 0). |
| **Arc** | Angle the arms are spread across, in degrees. Use 360 for a full circular spinner, 180 for a semi-circle, or any value in between (1 to 360, default 360). |
| **Starting Location** | Sets the first channel and the wiring scheme: wired from the center, from the end (outside) or center alternate, each clockwise or counterclockwise. See the list above. The default is **End Counter Clockwise**. |
| **Zig-Zag Start** | When checked, the wiring alternates direction between arms (inwards on one arm, outwards on the next, and so on). Not available when one of the **Center Alternate** choices is selected. |

The rows below these are the same for all models. See [Model Settings](model-attribute/README.md).
