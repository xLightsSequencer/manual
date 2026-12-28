# Color Wash

![Icon](<../../.gitbook/assets/image (175).png>)

![Sequencer Grid](<../../.gitbook/assets/image (190).png>)

![Settings of the Color Wash effect](<../../.gitbook/assets/effect-color-wash-settings.png>)

The Color Wash effect shows the whole model in one color that fades to the next color of the palette over time. Can be effective if multiple colors are selected and the effect is used as a background effect.

One or multiple colors can be used for the effect. If multiple colors are selected, Color Wash goes through them in order, as many times as **Count** says.

| Option/Settings | Description |
| --------------- | ----------- |
| **Count** | Number of times the effect goes through the selected colors (0.1 to 20.0, default 1.0). Has a value curve. |
| **Vertical Fade** | Bright in the middle, fading to black at the top and bottom of the model. |
| **Horizontal Fade** | Bright in the middle, fading to black at the left and right of the model. |
| **Reverse Fades** | Turns the fades around, so the edges are bright and the middle is dark. Only works when **Vertical Fade** or **Horizontal Fade** is ticked. |
| **Shimmer** | Makes the effect flicker quickly. Every other frame is dark. |
| **Circular Palette** | The last color fades back to the first color. If not selected, there will be a hard transition between the last color selected and the first color selected each time the colors repeat. |
