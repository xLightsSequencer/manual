# Morph

## Morph

![Icon](<../../.gitbook/assets/image (997).png>)

![Sequencer Grid](<../../.gitbook/assets/image (909).png>)

{% tabs %}
{% tab title="Start" %}
![Morph settings, Start tab](<../../.gitbook/assets/effect-morph-start.png>)
{% endtab %}

{% tab title="End" %}
![Morph settings, End tab](<../../.gitbook/assets/effect-morph-end.png>)
{% endtab %}

{% tab title="Options" %}
![Morph settings, Options tab, with Auto Repeat and the Swap Start and End button](<../../.gitbook/assets/effect-morph-options.png>)
{% endtab %}
{% endtabs %}

The Morph effect creates a Movement across a model of one or many strands of lights with a head and tail. The Morph effect looks best on mega trees, arches and matrix models but is not limited to those models.

In the Color selection there can be from 1 to 8 colors used for the morph. The color selection is from left to right.

| Colors selected | Head | Tail |
| --- | --- | --- |
| 1 | Color 1 | Color 1 |
| 2 | Color 1 | Color 2 |
| 3 | Color 1 | Changes from color 2 to color 3 |
| 4 or more | Changes from color 1 to color 2 | Changes from color 3 to color 4, and on through the other colors |

If you select four or more colors and only want the tail to change color, then set color 1 and color 2 to the same color. If a color gradient color is used then the color morphing can be almost infinite.

A morph can start anywhere and end anywhere on a model. It moves from a start line, between the points 1a and 1b, to an end line, between the points 2a and 2b. The points are set with X,Y coordinates on the Start and End tabs. X is horizontal, from 0 (left) to 100 (right). Y is vertical, from 0 (bottom) to 100 (top). With the default values the morph sweeps from the bottom to the top over the whole width of the model.

All the sliders have a value curve.

| Option/Setting | Description |
| --- | --- |
| **Start: X1a** | Horizontal position of the first start point (default 0, left). |
| **Start: Y1a** | Vertical position of the first start point (default 0, bottom). |
| **Start: X1b** | Horizontal position of the second start point (default 100, right). |
| **Start: Y1b** | Vertical position of the second start point (default 0, bottom). |
| **Start: Head Length** | The length of the head at the start (0 to 100, default 1). It changes to the head length of the End tab along the way. |
| **Start: Link Points** | When enabled, point 1b is the same as point 1a, so the morph starts at a single point instead of a line. **X1b** and **Y1b** are then grayed out. Off by default. |
| **Start: Quick Set** | <p>Quickly sets all the points for a commonly used morph. You can change them after that.</p><p><strong>Full Sweep Up</strong>, <strong>Down</strong>, <strong>Right</strong> and <strong>Left</strong> use the whole width or height of the model. <strong>Single Sweep Up</strong>, <strong>Down</strong>, <strong>Right</strong> and <strong>Left</strong> are a single line along the edge, for use with the repeat options.</p> |
| **End: X2a** | Horizontal position of the first end point (default 0, left). |
| **End: Y2a** | Vertical position of the first end point (default 100, top). |
| **End: X2b** | Horizontal position of the second end point (default 100, right). |
| **End: Y2b** | Vertical position of the second end point (default 100, top). |
| **End: Head Length** | The length of the head when the morph reaches the end points (0 to 100, default 1). |
| **End: Link Points** | When enabled, point 2b is the same as point 2a, so the morph ends at a single point. **X2b** and **Y2b** are then grayed out. Off by default. |
| **Options: Head Duration** | The percentage of the effect time that the head takes to cross the model (0 to 100, default 20). The rest of the time only the tail shows. In the sequencer grid this is the wide part of the effect. |
| **Options: Acceleration** | Changes the speed of the morph along the way (-10 to 10, default 0). Positive values speed up toward the end, negative values slow down. |
| **Options: Repeat Count** | The number of extra copies of the morph that are drawn beside it (0 to 250, default 0). For example, use it to repeat a single line on every strand of a tree. |
| **Options: Repeat Skip** | The distance in pixels between the copies (1 to 100, default 1). |
| **Options: Stagger** | Starts the copies one after the other instead of all together (-100 to 100, default 0). It can be set to positive or negative values for left or right sweeping type morphs. Small values look best (1-4). |
| **Options: Show Head at Start** | When enabled, the full head shows at the start position from the first frame, instead of growing in. With **Stagger**, the head of each copy shows before that copy starts to move. Off by default. |
| **Options: Auto Repeat** | When enabled, xLights works out how many copies are needed to cover the model, and **Repeat Count** is ignored. **Repeat Skip** is still used. Off by default. |
| **Options: Swap Start and End** | Button to quickly swap the start and end points of a morph, including their value curves, which effectively reverses the morph. |

## Setting the points with the mouse or your finger

{% tabs %}
{% tab title="Windows" %}
Open the Effect Assist window with **View > Windows > Effect Assist** or its button on the toolbar. By default it opens by itself when you select a Morph effect. The window displays a grid with the four points. If you move a slider of the morph effect, the Effect Assist window shows exactly where the point is being moved to. You can also change the points on the grid:

* Drag a point to move it.
* Drag inside the shape to move the whole morph.
* Hold **Ctrl** while you drag to move only left and right, or **Ctrl+Shift** to move only up and down.
* Drag with the right mouse button on an empty part of the grid to draw a new start line. Hold **Ctrl** to draw a new end line.
* Double click to send each point to the nearest corner of the grid.

Moving a point on the grid turns off its value curves.
{% endtab %}

{% tab title="Mac" %}
Open the Effect Assist window with **View > Windows > Effect Assist** or its button on the toolbar. By default it opens by itself when you select a Morph effect. The window displays a grid with the four points. If you move a slider of the morph effect, the Effect Assist window shows exactly where the point is being moved to. You can also change the points on the grid:

* Drag a point to move it.
* Drag inside the shape to move the whole morph.
* Hold **Cmd** while you drag to move only left and right, or **Cmd+Shift** to move only up and down.
* Drag with the right mouse button on an empty part of the grid to draw a new start line. Hold **Cmd** to draw a new end line.
* Double click to send each point to the nearest corner of the grid.

Moving a point on the grid turns off its value curves.
{% endtab %}

{% tab title="iPad" %}
There is no Effect Assist window. The settings have a **Morph Editor** grid above the tabs. Drag the blue points 1a and 1b to set the start line, and the orange points 2a and 2b to set the end line.

Two controls also differ:

* **Quick Set** has its own list, with full sweeps, single sweeps and two diagonals.
* The swap button is called **Swap Start / End**. It also swaps the two **Link Points** settings.
{% endtab %}

{% tab title="Linux" %}
Same as Windows.
{% endtab %}
{% endtabs %}

![Effect Assist window with the start points 1a and 1b at the bottom and the end points 2a and 2b at the top](<../../.gitbook/assets/effect-morph-assist.png>)
