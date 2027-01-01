# Spirograph

![Icon](<../../.gitbook/assets/image (1068).png>)

![Sequencer Grid](<../../.gitbook/assets/image (157).png>)

![Spirograph effect settings](<../../.gitbook/assets/effect-spirograph-settings.png>)

The Spirograph effect draws the pattern that you get when a small circle rolls around the inside of a larger circle, with a pen fixed to the small circle. The color depends on how far the line is from the center: the first color of the palette is in the middle, and the next colors follow toward the outside. On a wide model you may see only the first color.

| Option/Settings | Description |
| --- | --- |
| **Speed** | How fast the pattern moves (0 to 50, default 10). Has a value curve. |
| **R - Radius of outer circle** | The size of the large, fixed circle (1 to 100, default 20). Has a value curve. |
| **r - Radius of inner circle** | The size of the small, rolling circle (1 to 100, default 10). Has a value curve. |
| **d - Distance** | How far the pen is from the center of the small circle (1 to 100, default 30). Has a value curve. |
| **a - Animation** | Changes the distance during the effect, so that the pattern grows and changes shape (-50 to 50, default 0). At 0 the shape stays the same. Has a value curve. |
| **Length** | How much of the pattern is drawn in each frame (0 to 50, default 20). Has a value curve. |
| **Width** | The thickness of the line (1 to 50, default 1). Has a value curve. |

{% hint style="info" %}
r (inner circle radius) should be the same as or smaller than R (outer circle radius). If it is larger, xLights uses the value of R for both.
{% endhint %}
