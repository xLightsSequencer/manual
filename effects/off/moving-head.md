# Moving Head

The Moving Head effect aims, moves and colors DMX moving heads. Put it on a moving head model, or on a group of them to move up to eight heads together. How to set up the model is on the [DMX Moving Head Advance](../../chapters/chapter-four-tabs/models/dmx-model/dmx-moving-head-advance.md) page. [Import Effects](../../chapters/chapter-five-menus/import.md#moving-heads) can convert the moves of heads that were sequenced with the [DMX](dmx.md) effect to Moving Head effects.

To let xLights place moving head effects for a whole song, see [Generate Moving Head Effects](../../chapters/chapter-five-menus/tools/generate-moving-head-effects.md).

{% hint style="info" %}
**iPad:** The effect has the same functions with simpler controls. Differences are noted under each tab. The iPad can't save presets.
{% endhint %}

### Fixtures

The **Fixtures** bar above the tabs decides which heads you edit. Tick the checkboxes **1** to **8**, or use the buttons:

| Button | Ticks |
| --- | --- |
| **All** / **None** | Every head, or no head. |
| **Evens** / **Odds** | Heads 2, 4, 6, 8, or heads 1, 3, 5, 7. |
| **Left** / **Right** | The first half or the second half of the heads. With an odd number of heads, the middle one belongs to **Left**. |

What you change on the tabs goes to the ticked heads only, so one effect can hold different settings for different heads. The number of a head is the fixture number that is set in the properties of its model.

When the effect is on one moving head and not on a group, the bar isn't shown, because there is only one head to edit. **Groupings** on the Position tab isn't shown either.

{% hint style="info" %}
**iPad:** Tap the buttons 1 to 8. They always show, also for one moving head. There are no **All**, **None**, **Evens**, **Odds**, **Left** and **Right** buttons.
{% endhint %}

### Position Tab

| Option/Settings | Description |
| --- | --- |
| **Grid** | Click or drag in the grid to set Pan and Tilt together. The point snaps to a grid line when it is near one, and the sliders move with it. |
| **Pan (deg)** | Pans the ticked heads (-180 to 180, default 0). It is also added to a fan or a path. Has a value curve. |
| **Tilt (deg)** | Tilts the ticked heads (-180 to 180, default 0). It is also added to a fan or a path. Has a value curve. |
| **Fan Pan** | Number of degrees between the heads in the pan direction, spread around the middle of the group (-180 to 180, default 0). Has a value curve. |
| **Fan Tilt** | The same in the tilt direction (-180 to 180, default 0). Has a value curve. |
| **Groupings** | Number of heads in each repeating group (1 to 6, default 1). Has a value curve. See the example below. |
| **Cycles** | How many times the path, the pattern, the value curves, the dimmer curve and the run through several colors repeat over the effect (0 to 10, default 1.0). A higher number makes them faster. A head with a fixed pan and tilt still doesn't move. |
| **Save Preset** | Saves these settings as a preset. Its picture shows the angle and the color of the heads. Click the picture to use the preset again. |

Example for **Groupings** with eight heads:

* **1**: all eight heads make one fan.
* **2**: heads 1, 3, 5 and 7 point the same way, and heads 2, 4, 6 and 8 point the same way.
* **4**: heads 1 to 4 make a fan, and heads 5 to 8 make the same fan again. Heads 1 and 5 point the same way, and so on.

<figure><img src="../../.gitbook/assets/effect-moving-head-position.png" alt="Position tab of the Moving Head effect with the fixtures bar, the pan and tilt grid, the sliders and saved presets" width="563"><figcaption></figcaption></figure>

### Dimmer Tab

The curve sets the brightness over the length of the effect, from left (start) to right (end).

* Click in the curve to add a point, and drag a point to move it.
* Select a point and press **Delete** to remove it. The first and last points can't be removed.
* **On** makes the heads bright for the whole effect. **Off** makes them dark.
* **Save Preset** saves the curve.

{% hint style="info" %}
**iPad:** There is an intensity slider and the presets On, Off, Fade In, Fade Out and Pulse. You can't edit the points of the curve.
{% endhint %}

### Pathing Tab

Draw a path that the heads follow. You draw it the same way as in the [Sketch](sketch.md) effect: **Shift** changes the type of the next segment, **Esc** ends the path, **Space** closes it, and **Delete** removes the selected point.

| Option/Settings | Description |
| --- | --- |
| **Continue** | Goes on drawing at the end of the path. |
| **Clear** | Removes the path. |
| **Close** | Joins the end of the path to its start. |
| **Scale** | Makes the movement smaller or larger without drawing the path again (-10 to 10, default 0). Has a value curve. |
| **Time Offset** | Staggers the heads so that they aren't all at the same place on the path (-100 to 100, default 0). Has a value curve. |
| **Ignore Pan** | Ignores the pan part of the path. |
| **Ignore Tilt** | Ignores the tilt part of the path. |
| **Save Preset** | Saves the path. Click its picture to use it again. A circle and a diamond come with xLights. |

The red text "Path crosses behind the fixture - may cause a fast pan/tilt snap" warns that the head may have to spin round quickly at that place. Move the path away from there if you don't want that.

<figure><img src="../../.gitbook/assets/effect-moving-head-pathing.png" alt="Pathing tab of the Moving Head effect with a circle drawn as the path" width="563"><figcaption></figcaption></figure>

{% hint style="info" %}
**iPad:** Drag points, or add a line or a curve, with the buttons at the canvas. **Path Presets** has Circle, Diamond and Sweep.
{% endhint %}

### Pattern Tab

The Pattern tab generates the pan and tilt movement from a parametric shape instead of a hand-drawn path. Tick **Enable Pattern** and pick a shape, and the effect works out the pan and tilt values that make the selected heads trace that shape.

The pattern can be rotated, and the rotation can be animated across the duration of the effect using a Value Curve, so the shape sweeps or spins as it plays.

A pattern replaces **Pan**, **Tilt** and the fans of the Position tab. Use **Pan Center** and **Tilt Center** to aim it. **Ignore Pan** and **Ignore Tilt** on the Pathing tab also work on the pattern.

| Option/Settings | Description |
| --- | --- |
| **Enable Pattern** | Turns the pattern on. |
| **Shape** | Circle, Eight, Line, Line2, Diamond, Square, SquareChoppy, SquareTrue, Leaf or Lissajous. |
| **Pan Size** | How far the shape goes to each side of its center, in degrees (0 to 180, default 90). With 90, the head pans from -90 to 90. |
| **Tilt Size** | The same in the tilt direction (0 to 180, default 45). |
| **Pan Center** | Middle of the shape in the pan direction (-180 to 180, default 0). |
| **Tilt Center** | Middle of the shape in the tilt direction (-180 to 180, default 0). |
| **Rotation** | Turns the shape (0 to 360, default 0). Has a value curve. |
| **Start Offset** | Where on the shape the heads start (0 to 360, default 0). |
| **Head Spread** | Spreads the heads along the shape, so that they follow each other (-360 to 360, default 0). Works only when the effect is on a model group. |
| **X Frequency**, **Y Frequency** | Number of swings in each direction (0 to 32, default 2 and 3). Only for Lissajous. |
| **X Phase**, **Y Phase** | Starting point of the swing in each direction (0 to 360, default 90 and 0). Only for Lissajous. |
| **Save Preset** | Saves the pattern. |

<figure><img src="../../.gitbook/assets/effect-moving-head-pattern.png" alt="Pattern tab of the Moving Head effect with Enable Pattern ticked and the shape Circle" width="350"><figcaption></figcaption></figure>

{% hint style="info" %}
**iPad:** The sizes and centers are called **Width**, **Height**, **X Offset** and **Y Offset**.
{% endhint %}

### Control Tab

#### Color Tab

Use the color circle for heads that mix their colors.

* Click in the color circle to choose a color for all ticked heads. A numbered circle marks it.
* Click another place to add a color. You can have up to 8. With several colors the effect does a color wash through them in the order of the numbers.
* Hold **Shift** and drag a numbered circle to change its color.
* Click a numbered circle to remove it, or press **Delete** to remove the active one.
* The bar at the bottom dims the active color.
* **Ctrl+click** (**Cmd+click** on a Mac) in the color circle opens the color picker, for an exact color.

<figure><img src="../../.gitbook/assets/effect-moving-head-color.png" alt="Color tab with the color circle, three numbered colors and the brightness bar" width="563"><figcaption></figcaption></figure>

#### ColorWheel Tab

This tab shows only for heads that have a color wheel instead of color mixing. It shows the colors that are set in the model. Click a color to use it. You can add as many as the wheel has. With several colors, the effect shows one after the other in the order of the numbers. Click a numbered circle to remove it, or press **Delete** to remove the active one. You can't dim a color here: use the **Dimmer** tab.

**Auto Shutter** closes the shutter while the wheel turns to the first color or to the next one, so that the colors in between aren't seen. It needs **Color Wheel Delay(ms)** in the properties of the model. With a delay of 0 it does nothing.

<figure><img src="../../.gitbook/assets/effect-moving-head-colorwheel.png" alt="ColorWheel tab with the colors of the wheel and one numbered color" width="563"><figcaption></figcaption></figure>

#### Enable Shutter

**Enable Shutter**, below both tabs, holds the shutter open with the **Shutter On** value from the model. **Auto Shutter** still closes it while the wheel turns. If a head stays dark although it has a color and the dimmer is up, try this first.

{% hint style="info" %}
**iPad:** You choose one color, or one color of the color wheel. For a wash through several colors, use the desktop.
{% endhint %}

### Beam Tab

The Beam tab drives the parts that shape the light. Tick a feature to use it. The model must have the matching channel, gobo wheel, prism or strobe range, which you set in its properties. A model can have up to two gobo wheels with named slots.

| Option/Settings | Description |
| --- | --- |
| **Zoom (%)** | Width of the beam; 0 is the narrowest (0 to 100, default 50). |
| **Iris (% open)** | How far the iris is open (0 to 100, default 100). |
| **Focus (%)** | Focus of the beam (0 to 100, default 50). |
| **Frost (%)** | Amount of frost, which softens the beam (0 to 100, default 0). |
| **Strobe (Hz)** | Flashes per second (0 to 50, default 5). 0 leaves the shutter open. |
| **Gobo Wheel 1**, **Gobo Wheel 2** | The gobo to project, by its name or slot number. |
| **Rotate (rpm)** (below a gobo wheel) | Turns the gobo (-120 to 120, default 0). Negative values turn it counterclockwise. |
| **Shake (Hz)** | Shakes the gobo (0 to 20, default 5). Choose a gobo first. |
| **Prism** | The prism to use, or **Off** for none. |
| **Rotate (rpm)** (below the prism) | Turns the prism (-120 to 120). |
| **Color Scroll (rpm)** | Spins the color wheel (-120 to 120, default 10). |

All sliders on this tab have value curves.

<figure><img src="../../.gitbook/assets/effect-moving-head-beam.png" alt="Beam tab of the Moving Head effect with Gobo Wheel 1 ticked and a gobo chosen" width="468"><figcaption></figcaption></figure>

{% hint style="info" %}
**iPad:** Each feature has its own switch, such as **Set Zoom** or **Rotate Gobo 1**. The gobo wheels are called **Gobo 1** and **Gobo 2**.
{% endhint %}

### Link Tab

Tick **Link end position to next Moving Head effect (forces Dimmer to 0 at end)** to move the heads in the dark, so that they are already in place when the next effect starts. The text on the tab shows the position that is used.

* The next effect on the same row must be a Moving Head effect. If it isn't, the tab says so.
* The dimmer goes to 0, and the **Dimmer**, **Pathing** and **Pattern** tabs are grayed out and marked **(Linked)** as long as the link is on.

{% hint style="info" %}
**iPad:** The tab also has a **Re-sync** button. Tap it after you change the next effect.
{% endhint %}

### Status Tab

This tab shows the settings that are stored for each head. **Reset to Default** clears the settings of the effect.

### Presets

The **Position**, **Dimmer**, **Pathing** and **Pattern** tabs each have their own presets. Each preset is a file in the **mhpresets** folder of your show folder, so they go along when you copy the show folder.

To remove one, right-click its picture and choose **Delete Preset**.
