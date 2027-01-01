# Bars

![Icon](<../../.gitbook/assets/image (958).png>)

![Sequencer Grid](<../../.gitbook/assets/image (513).png>)

![Settings of the Bars effect](<../../.gitbook/assets/effect-bars-settings.png>)

The Bars effect creates straight edged multiple color bars that move across a model. The edges may be hard, highlighted or 3D (soft).

| **Options/Setting** | **Description** |
| ------------------- | --------------- |
| **Palette Rep** | <p>Number of times the color palette repeats across the model (1 to 5, default 1).</p><p>If 2 colors are selected and this value is 3, each color appears 3 times, so there are 6 bars.</p><p>Has a value curve.</p> |
| **Cycles** | <p>How far the bars move during the effect (0 to 30.0, default 1.0). In one cycle they move by one full set of palette colors.</p><p>With 2 colors and 3 cycles, each pixel changes color 6 times. At 0 the bars stand still.</p><p>Has a value curve.</p> |
| **Direction** | Which way the bars move (default **up**). See the table below. |
| **Angle** | Direction of movement for **Custom** (-180 to 180, default 90): 0 is right, 90 is up, -90 is down and 180 is left. Has a value curve. |
| **Center Point** | Where the center is for the expand, compress and **Custom Horz**/**Custom Vert** directions (-100 to 100, default 0). Negative values move it down or to the left. Has a value curve. |
| **Highlight** | A single row of white is set at the leading edge of each color. |
| **Use First Color for Highlight** | Uses the first color of the palette for the highlight, instead of white. That color is then not used for a bar. Needs at least two colors. |
| **3D** | The trailing edge of each color fades to black. |
| **Gradient** | When selected, causes the different colors to merge into each other as a gradient rather than as a sharp change. |

| Direction | Movement |
| --------- | -------- |
| **up**, **down** | Bars move up or down a model. |
| **expand** | Bars start at the center and move outward towards the top and bottom. |
| **compress** | Bars start at the top and bottom edges of a model and move to the center. |
| **Left**, **Right** | Bars move to the left or to the right. |
| **H-expand** | Bars start at the horizontal middle of the model and expand towards the left and right edges. |
| **H-compress** | Bars start at the left/right edges of the model and move in towards the horizontal center of the model. |
| **Alternate Up**, **Alternate Down**, **Alternate Left**, **Alternate Right** | Bars don't glide but jump one whole bar at a time. In each cycle they jump once for every bar on the model. With 3 colors, a **Palette Rep** of 4 and 2 cycles, that is 24 color changes (2 cycles * (3 colors * 4 reps)). |
| **Custom Horz**, **Custom Vert** | Bars stand still until you add a value curve to **Center Point**. The bars then follow the curve, sideways or up and down. |
| **Custom** | Bars move in the direction of **Angle**. |

{% hint style="success" %}
To make the bars ramp up in brightness, add an On effect on the layer above with a **Start Intensity** of 0 and an **End Intensity** of 100. Make it white, leave **Cycle Count** at 1, and set its layer blending to **Brightness**.
{% endhint %}
