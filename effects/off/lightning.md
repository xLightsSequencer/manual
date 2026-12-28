# Lightning

![Icon](<../../.gitbook/assets/image (637).png>)

![Sequencer Grid](<../../.gitbook/assets/image (509).png>)

![Lightning settings with the default values](<../../.gitbook/assets/effect-lightning-settings.png>)

The Lightning effect generates a vertical lightning bolt type of effect. The bolt grows over the first frames of the effect and then keeps flickering. The whole bolt is drawn in the first selected color; other colors are not used.

| Option/Settings | Description |
| --- | --- |
| **Number of Segments** | Defines the number of zigzag segments to be used in the effect (1 to 50, default 10). Has a value curve. |
| **Width of Bolt** | Controls how far the zigzag swings to the sides (1 to 20, default 5). A value of 1 will form a straight vertical line. Has a value curve. |
| **Forked Lightning** | Tick **Yes** to split the bolt into two branches partway along. Off by default. |
| **Top X Location** | Moves the bolt sideways from the center of the model, in pixels (-50 to 50, default 0). Negative values move it to the left, positive values to the right. Has a value curve. |
| **Top Y Location** | Moves the start of the bolt away from the edge, in pixels (0 to 100, default 0). It is measured from the bottom when **Direction** is **Up**, and from the top when it is **Down**. Has a value curve. |
| **X Movement** | Moves the bolt sideways during the effect (-50 to 50, default 0). Positive values move it to the right, negative values to the left. At 0 it stays in place. |
| **Width** | The thickness of the line of the bolt (1 to 7, default 1). |
| **Direction** | **Up** (default) draws the bolt from the bottom to the top, **Down** from the top to the bottom. |
