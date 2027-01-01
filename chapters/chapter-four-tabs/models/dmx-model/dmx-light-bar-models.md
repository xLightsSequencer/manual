# DMX Light Bar Models

These models are for DMX fixtures that have a row or a grid of cells, where each cell has its own channels. The preview draws every cell, and you can use normal pixel effects on them.

| Type | Use it for | A new model has |
| --- | --- | --- |
| LED Bar | Bars and battens with color cells | 8 RGB cells in one row |
| Blinder | Blinders with white lamps | 2 by 2 white cells |
| Strobe Bar | Strobes with white cells | 8 white cells in one row |
| Moving Bar | Bars that tilt, or tilt and zoom | 8 RGBW cells in one row and a tilt channel |

The four types have the same settings. The type only sets the starting values, so a color strobe with 3 rows is fine as a Strobe Bar or as an LED Bar.

To add one, click the **DMX** button on the **Layout** tab, choose the type and draw the model in the preview. On the iPad, choose it in the **Add Model** list of the Layout Editor, where the names start with "DMX", for example **DMX LED Bar**.

![The menu of the DMX button with all DMX model types](<../../../../.gitbook/assets/layout-dmx-add-menu.png>)

If the manufacturer has a GDTF file for the fixture, you can [import it](../dmx-model.md#import-a-fixture-from-a-gdtf-file). A fixture with repeated cells and no pan becomes a light bar.

## Set up the channels

![The properties of an LED Bar model](<../../../../.gitbook/assets/layout-dmx-led-bar-properties.png>)

Look up the channel list of the mode that your fixture is set to. Then:

1. Set **# Columns** and **# Rows** to the number of cells.
2. In **Cell Channels**, type one letter for each channel of a cell, in the order of the manual. For example, `RGBW` is a cell with red, green, blue and white.
3. In **Channels Before Cells** and **Channels After Cells**, type the letters of the channels for the whole fixture. For example, `DS` before the cells is a master dimmer and then a strobe channel.
4. Compare **# Channels** with the manual. xLights works it out from the letters, so you can't type it.

These are the letters:

| Letter | Channel | In a cell | Before or after the cells |
| --- | --- | --- | --- |
| R, G, B, W | Red, green, blue, white | Yes | No |
| A | Amber | Yes | No |
| U | UV | Yes | No |
| D | Dimmer | Yes | Yes |
| S | Strobe | Yes | Yes |
| T | Tilt | Yes | Yes |
| Z | Zoom | Yes | Yes |
| F | The fine channel of the D, T or Z in front of it | Yes | Yes |
| - | A channel you don't use | Yes | Yes |

For example, a bar with the channels tilt, tilt fine, master dimmer, strobe and then 8 RGBW cells has `TFDS` before the cells and `RGBW` as cell channels.

## Properties

| Property | Description |
| --- | --- |
| # Columns | Cells in a row (1 to 128, default 8, Blinder 2). |
| # Rows | Rows of cells (1 to 64, default 1, Blinder 2). A model can have up to 512 cells. |
| Cell Channels | The channels of one cell. See above. |
| Channels Before Cells | The channels of the fixture in front of the cells. |
| Channels After Cells | The channels of the fixture behind the cells. |
| Cell Layout | **Per Cell**: all channels of cell 1, then those of cell 2. **Grouped by Color**: the red of all cells, then the green of all cells, and so on. |
| Cell 1 At | The corner with the first cell: **Top Left** (default), **Top Right**, **Bottom Left** or **Bottom Right**. |
| Zig Zag | Every second row runs the other way. Shown with more than one row. |
| White | What the white LEDs do with colors. See [White](#white). |
| Max Flash Rate | The highest flash rate of the SFX effect in flashes a second (0 to 30, 0 = no limit). See [Strobe](#strobe). |
| Dimmer Level | The value of the master dimmer (0 to 255, default 255). Shown if the fixture has a D channel. |
| Tilt Range (deg) | How far the bar tilts when the channel goes from 0 to 255 (0 to 720, default 180). Shown with a T channel. |
| Tilt Travel Time (ms) | How long the bar needs for the whole range (0 to 60000, 0 = instant, a new Moving Bar has 1500). |
| Tilt Hold | The tilt value while no effect moves the bar (0 to 255, default 128). |
| Zoom At 0 (deg), Zoom At 255 (deg) | The beam angle at both ends of the zoom channel (1 to 120, default 4 and 40). Shown with a Z channel. |
| Zoom Hold | The zoom value while no effect changes it (0 to 255, default 0). |
| # Channels | The number of channels. Read-only. |
| Number of Fixed Channels | Channels that are held at a value you set. See [Fixed channels](../dmx-model.md#fixed-channels). |
| Shutter Properties | What the strobe channel does at which values. See [Strobe](#strobe). |
| Beam Properties | How long and wide the beams are drawn in the preview. |

{% hint style="info" %}
**iPad:** The properties are the same, but some names also show the letters you can use, such as **Cell Channels (RGBWAUDSTZF-)**.
{% endhint %}

### White

The **White** setting is shown for cells that have white and at least one of red, green and blue:

| White | Meaning |
| --- | --- |
| Mix | The white part of a color is made with the white LEDs instead of with red, green and blue (default). |
| Add | The white LEDs are added to red, green and blue, for the most light. |
| RGB Only | Colors use only red, green and blue. |

### Strobe

If the fixture has an S channel, the preview can show the strobe. The ranges in **Shutter Properties** tell xLights what each value does. A new model is open from 0 to 9 and strobes from 1 to 20 Hz between 10 and 255. Change them to match the manual. The rows are described in [Shutter](../dmx-model.md#shutter).

{% hint style="danger" %}
Flashing lights can cause seizures in people with photosensitive epilepsy. The usual advice is 3 flashes a second or fewer. **Max Flash Rate** limits only the SFX effect. It doesn't limit the DMX effect, a strobe made with other effects, or the fixture's own programs. Warn your visitors if your show has strobes.
{% endhint %}

## Tilt and zoom

![The properties of a Moving Bar model with the tilt and zoom rows](<../../../../.gitbook/assets/layout-dmx-moving-bar-properties.png>)

Add a T to the channels of the fixture for a bar that tilts as a whole, or to the cell channels if each cell tilts. Add a Z in the same way for zoom. A new Moving Bar has a tilt channel but no zoom channel.

Set **Tilt Range (deg)** and **Tilt Travel Time (ms)** from the manual. The preview then moves as slowly as the real bar, and **Tools > Check Sequence** warns when a sequence asks the bar to move faster than it can.

Normal color effects leave the bar at **Tilt Hold** and **Zoom Hold**. Use the DMX effect or the [SFX effect](../../../../effects/off/sfx.md) to move it.

Other models can follow the tilt of the bar in the preview. Set their **Motion Parent** to the bar and their **Motion Part** to **Tilt**. See [Motion Parent and Motion Part](dmx-servo-and-skull-models.md#motion-parent-and-motion-part).

## Effects on light bars

With the **Default** render style, a light bar is a small matrix with one pixel for each cell. Effects such as Color Wash, Bars or Pictures work as on any matrix. In a [model group](../../model-groups.md), each cell is a pixel too.

| Render style | What the effect sees |
| --- | --- |
| Default | A grid with one pixel for each cell |
| Per Preview | The cells as they are placed in the preview |
| Single Line | All cells in one row |
| As Pixel | The whole fixture as one pixel |
| DMX Channels | The channels themselves, one pixel for each |

The [DMX effect](../../../../effects/off/dmx.md) uses **DMX Channels** by itself, so you don't have to choose it.

A new model also gets submodels for the special channels that it has: **White** (if it also has RGB), **Amber**, **UV** and **Strobe**. Put an effect on one of them to control only those channels. To add them to a model you already have, open its [SubModels](../../sub-models.md), click **Import** and choose **Add Default SubModels**.
