# Marquee

![Icon](<../../.gitbook/assets/image (1058).png>)

![Sequencer Grid](<../../.gitbook/assets/image (720).png>)

{% tabs %}
{% tab title="Settings" %}
![Marquee settings, Settings tab](<../../.gitbook/assets/effect-marquee-settings.png>)
{% endtab %}

{% tab title="Position" %}
![Marquee settings, Position tab, with the Scale and Center controls](<../../.gitbook/assets/effect-marquee-position.png>)
{% endtab %}
{% endtabs %}

The Marquee effect displays scrolling lines or bands of pixels around the edge of a model or from one end of a line to the other. One or multiple colors can be used for the effect. If multiple colors are selected, then the bands of the effect will be sequentially selected from the colors chosen.

| Option/Settings | Description |
| --- | --- |
| **Band Size** | How many pixels in a row light up in each band (1 to 100, default 3). Has a value curve. |
| **Skip Size** | How many pixels stay dark between two bands (0 to 100, default 0). At 0 there is no gap. Has a value curve. |
| **Thickness** | Controls the thickness of the marquee effect ie how many pixels wide (1 to 100, default 1). It grows from the edge toward the center. Has a value curve. |
| **Stagger** | Shifts the inner rows of pixels along the edge, so that thick bands slant (0 to 50, default 0). Only visible if the thickness is more than 1. Has a value curve. |
| **Speed** | Controls the speed at which the marquee effect moves around (0 to 50, default 3). At 0 it stands still. Has a value curve. |
| **Start Pos** | Shifts the start position (0 to 100, default 0). Has a value curve. |
| **Reverse** | Runs the bands the other way around. On a matrix they run counterclockwise, or clockwise with **Reverse** on. Off by default. |
| **Scale X, Scale Y** | The width and the height of the marquee as a percentage of the model (1 to 100, default 100). A smaller marquee sits in the lower left corner; use **X-axis Center** and **Y-axis Center** to move it. Both have a value curve. |
| **Offsets In Pixels** | When enabled, **X-axis Center** and **Y-axis Center** are a number of pixels instead of a percentage of the model. Off by default. |
| **X-axis Center, Y-axis Center** | Moves the marquee within the model (-100 to 100, default 0). Positive values move it to the right or up. Both have a value curve. |
| **Wrap X, Wrap Y** | When enabled, the part of the marquee that moves off one edge of the model comes back on the opposite edge instead of being cut off. Off by default. |

{% hint style="info" %}
**iPad:** Below the tabs there is also a square pad called **Position**. Drag the dot on it to set the X-axis and the Y-axis center together.
{% endhint %}
