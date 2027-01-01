# On

![Icon](<../../.gitbook/assets/image (1078).png>)

![Sequencer Grid](<../../.gitbook/assets/image (535).png>)

![Settings of the On effect](<../../.gitbook/assets/effect-on-settings.png>)

The On effect turns every pixel on for a given model/group.

Prerequisite information: The On effect uses the first color selected in the palette. A second color is only used with **Shimmer**. The first color can also be a gradient.

| **Options/Setting** | **Description** |
| ------------------- | --------------- |
| **Start Intensity** | Brightness at the start of the effect (0 to 100, default 100). |
| **End Intensity** | Brightness at the end of the effect (0 to 100, default 100). |
| **Transparency** | How much of the layers below shows through (0 to 100, default 0). At 100 the effect is invisible. Has a value curve. |
| **Cycle Count** | Number of times the change from start to end intensity runs during the effect (0 to 100.0, default 1.0). If set to 2, it runs twice. |
| **Shimmer** | Makes the effect flicker quickly (default off). With one color, every other frame is dark. With two colors, the frames alternate between the first and the second color. |

{% hint style="success" %}
A start intensity of 0 and an end intensity of 100 gives a ramp up. If both are the same, the lights come on and go off with hard edges.
{% endhint %}

{% hint style="success" %}
Click on the "Shimmer" to get a shimmer effect.
{% endhint %}
