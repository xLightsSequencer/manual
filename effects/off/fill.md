# Fill

![Icon](<../../.gitbook/assets/image (480).png>)

![Sequencer Grid](<../../.gitbook/assets/image (196).png>)

![Settings of the Fill effect](<../../.gitbook/assets/effect-fill-settings.png>)

The Fill effect starts from the left, right, bottom or top edge and fills the model up to the **Position** value.

The position doesn't move by itself. Give it a value curve, for example a Ramp from 0 to 100, to fill the model during the effect. With other curves you can make it do precise dynamic positioning.

If you select multiple colors, the filled area is a gradient of those colors. Tick **Change Color based on Time** to fade between the colors during the effect instead.

| Option/Settings | Description |
| --------------- | ----------- |
| **Position** | How far the model is filled, in percent (0 to 100, default 100). Has a value curve. |
| **Band Size** | Divides the filled area into bands of this many pixels, each in the next color (0 to 250, default 0). 0 means no bands. Only with **Change Color based on Time**. Has a value curve. |
| **Skip Size** | Number of dark pixels between the bands (0 to 250, default 0). Only with **Change Color based on Time**. Has a value curve. |
| **Offset** | Moves the point where the fill starts (0 to 100, default 0). Has a value curve. |
| **Offset in Pixels** | The offset is a number of pixels (default on). When off, it is a percentage of the model. |
| **Change Color based on Time** | The filled area has one color, which fades through the palette during the effect (default off). With a **Band Size** above 0 it shows bands of fixed colors instead. |
| **Wrap** | With an offset, the fill continues at the other side when it reaches the end of the model (default on). When off, it only fills the space between the offset and the end. |
| **Direction** | Determines the direction that the effect starts and ends (default **Up**). |
| **Up** | Starts at bottom and moves up. |
| **Down** | Starts at top and moves down. |
| **Left** | Starts at right and moves left. |
| **Right** | Starts at left and moves right. |
