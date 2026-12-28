# Sphere Model

### Sphere Model

![Sphere model in the 3D preview](<../../../.gitbook/assets/image (521).png>)

Use a Sphere for a ball of lights, or for part of one, such as a half ball against a wall. The strings run between the bottom and the top of the ball.

Click the **Sphere** button on the Layout tab and drag in the preview to draw one.

{% hint style="info" %}
**iPad:** in **Tools > Edit Layout...**, tap the **+** button, choose **Sphere** and tap where it should go. The settings are the same, with one extra row, **Direction**, which you can leave as it is. **Low Definition Factor** is called **Low Def Factor** there and is in the **Model** section. See [Layout Editor on the iPad](../../chapter-seven-ipad/layout-editor.md).
{% endhint %}

![Property list of a half Sphere with 18 strings of 10 nodes](../../../.gitbook/assets/layout-sphere-settings.png)

| **Options/Settings** | **Description** |
| --- | --- |
| **Degrees** | How much of the ball the strings go around (45 to 360, default 360). 360 is a full sphere, 180 is a half sphere. |
| **Southern Latitude** | Where the lights start at the bottom, in degrees below the middle of the ball (-89 to -1, default -86). Closer to -89 is closer to the bottom pole. |
| **Northern Latitude** | Where the lights end at the top, in degrees above the middle of the ball (1 to 89, default 86). Closer to 89 is closer to the top pole. |
| **Alternate Nodes** | Skips every other node so the string can be wired up and back down, preventing wire splicing. Not available while **Don't Zig Zag** is on. |
| **Don't Zig Zag** | Every strand starts at the same end, instead of going up one strand and down the next. Not available while **Alternate Nodes** is on. |
| **# Strings** | The physical number of strings for the model (1 to 10000, default 10). |
| **Nodes/String** | The physical number of light nodes, bulbs or pixels per string (1 to 10000, default 10). For dumb strings (the whole string is one color) this is labelled **Lights/String**. |
| **Strands/String** | Number of strands each string is folded into (1 to 2500, default 1). 1 has no folds. 2 has one zig-zag/fold. The box turns red when it doesn't divide evenly into **Nodes/String**. |
| **Starting Location** | Where the first node is: **Top Left**, **Top Right**, **Bottom Left** (default) or **Bottom Right**. |
| **Low Definition Factor** | Percentage of the normal detail used for this model when [Low Definition Render](../../chapter-five-menus/file/settings/sequences.md) is on (1 to 100, default 100). Not shown for dumb strings (the whole string is one color). |

The rows below these are the same for all models. See [Model Settings](model-attribute/README.md).
