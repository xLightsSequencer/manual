# Tendrils

## Tendril

![Icon](<../../.gitbook/assets/image (195).png>)

![Sequencer Grid](<../../.gitbook/assets/image (481).png>)

![Tendril effect settings](<../../.gitbook/assets/effect-tendril-settings.png>)

The Tendril effect looks like a twisting, threadlike structure. You can think of tendrils as the pattern you would see if you took a piece of string, held it just above a flat surface and moved it around. As you do so, the string would leave a trail which did not exactly match the movements but was a result of them. The settings let you control the movement of the string and how the string behaves.

With more than one color, the string blends from the first color of the palette to the last during the effect.

| Option/Settings | Description |
| --- | --- |
| **Movement** | How the end of the string is moved (default **Circle**). See the list below. |
| **Tune Movement** | Adjusts the selected movement (0 to 20, default 10). It works differently for each movement, see the list below. Not available with **Manual**. Has a value curve. |
| **Thickness** | How thick the string is (1 to 20, default 3). Has a value curve. |
| **Friction** | How much the surface resists the string (0 to 20, default 10). When set low, friction is high and the string won't move much. When set high, the string will wildly flap about. |
| **Dampening** | How quickly the string tries to get back in line with the tail (0 to 20, default 10). When set low it comes back quickly. When set high it can take a long time to align. |
| **Tension** | This behaves much like dampening (0 to 39, default 20). When set low, the tail of the string tends to stay still and only the moving end moves much. |
| **Trails** | How many lines are drawn (1 to 20, default 1). On small models, or with a high thickness, you won't see the extra lines. On larger models the tendril frays into several lines, like a partially unraveled rope. |
| **Length** | How long the string is, in segments (5 to 100, default 60). |
| **Speed** | How often the string is updated (1 to 10, default 10). A lower number makes the movement slower and jerkier. 9 and 10 look the same. |
| **Horizontal Offset**, **Vertical Offset** | Moves the whole effect sideways or up and down (-100 to 100, default 0). Both have a value curve. |
| **Manual X**, **Manual Y** | The position of the end of the string (0 to 100, default 0). Only available when **Movement** is **Manual**. Both have a value curve. |

### Movements

| Movement | What the string does | What Tune Movement does |
| --- | --- | --- |
| **Random** | Moves to a random place in each frame. This creates dramatic but random movements. | How far each movement is. Smaller means smaller movements. |
| **Square** | Moves around the edge of the model from corner to corner, counterclockwise. | How many steps it takes from one corner to the next. Larger numbers are slower. |
| **Circle** | Moves clockwise in a circle around the center of the model. | How far it turns in each step. Larger numbers are faster. |
| **Horizontal Zig Zag** | Moves left to right and back again while it slowly moves up and down the model. With the right settings this can almost look like a spiral tree. | The number of zig zags each time it crosses the model. Larger numbers give fewer zig zags. |
| **Horiz. Zig Zag Return** | The same as **Horizontal Zig Zag**, but the string goes straight back to the start at the end of the zig zag. | The same as **Horizontal Zig Zag**. |
| **Vertical Zig Zag** | Moves up and down while it slowly moves left to right and back. | The number of zig zags each time it crosses the model. Larger numbers give fewer zig zags. |
| **Vert. Zig Zag Return** | The same as **Vertical Zig Zag**, but the string goes straight back to the start at the end of the zig zag. | The same as **Vertical Zig Zag**. |
| **Music Line** | Moves left and right. The height follows the level of the music. | How fast it moves left and right. Larger numbers are faster. |
| **Music Circle** | Moves clockwise in a circle. The distance from the center follows the level of the music. | How fast it moves around the circle. Larger numbers are faster. |
| **Manual** | Goes to the place set with **Manual X** and **Manual Y**. Use value curves to draw your own path. | Not used. |
