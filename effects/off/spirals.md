# Spirals

![Icon](<../../.gitbook/assets/image (590).png>)

![Sequencer Grid](<../../.gitbook/assets/image (504).png>)

![Spirals effect settings](<../../.gitbook/assets/effect-spirals-settings.png>)

The Spirals effect wraps bands of color around the model, like the stripes of a candy cane. One or multiple colors can be used, but this effect looks best with at least two colors selected.

| Option/Settings | Description |
| --- | --- |
| **Palette Rep** | How many times the colors of the palette are repeated around the model (1 to 5, default 1). A higher number gives more bands. Has a value curve. |
| **Spiral Wraps** | How many times each band wraps around the model from bottom to top (-30.0 to 30.0, default 2.0). 0 gives vertical lines. A negative number makes the bands lean the other way. Has a value curve. |
| **Thickness** | How much of the space each band fills (0 to 100, default 50). At 100 there are no gaps between the bands. Has a value curve. |
| **Movement** | The speed and direction in which the bands move (-20.0 to 20.0, default 1.0). 0 stands still and a negative number moves them the other way. Has a value curve. |
| **Blend** | Off: each band has its own color. On: every band blends through the palette from the bottom to the top of the model. |
| **3D** | Each band fades from one edge to the other, which makes it look rounded. |
| **Reverse 3D** | Puts the fade on the other edge of the bands. Only available when **3D** is ticked. |
| **Grow** | The bands get thicker while they move. |
| **Shrink** | The bands get thinner while they move. |

Tick both **Grow** and **Shrink** to make the bands grow and then shrink again.

**Movement** sets how often this happens. At 1.0 it happens once during the effect, and at 3.0 three times. At 0 the bands keep the same thickness.
