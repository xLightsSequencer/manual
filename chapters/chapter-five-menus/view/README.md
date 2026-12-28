# View

## View

![View menu with Zoom In, Zoom Out, Toolbars, Perspectives and Windows](<../../../.gitbook/assets/menu-view.png>)

The View menu enables you to zoom in or out on the sequencer grid, choose which toolbars and windows are open, and save window arrangements as perspectives.

### ![Zoom In icon](<../../../.gitbook/assets/view-icon-zoom-in.png>) Zoom In

Selecting this option while on the Sequencer tab will zoom in on the details on the sequencer grid. Use this for fine tuning timing marks or effects.

Zooming in can be performed by:

* Selecting **View > Zoom In** from the menu
* Clicking the Zoom In icon on the toolbar ![Zoom In icon](<../../../.gitbook/assets/view-icon-zoom-in.png>)
* Using the **+** (plus) key on the keyboard

### ![Zoom Out icon](<../../../.gitbook/assets/view-icon-zoom-out.png>) Zoom Out

Selecting this option while on the Sequencer tab will zoom out of the details on the sequencer grid. Use this for seeing more of the sequence.

Zooming out can be performed by:

* Selecting **View > Zoom Out** from the menu
* Clicking the Zoom Out icon on the toolbar ![Zoom Out icon](<../../../.gitbook/assets/view-icon-zoom-out.png>)
* Using the **-** (minus) key on the keyboard

More ways to zoom are in [Timeline and Waveform](../../chapter-four-sequencer/timeline-and-waveform.md#zoom-in-and-zoom-out).

### Previews

This submenu is only there when your show has more previews than the House Preview. Click a preview to open it in its own window, and click it again to close it. With three or more extra previews, **Show All** opens all of them.

### Toolbars

Click a toolbar in this submenu to show or hide it. The ones that are shown have a check mark.

| Toolbar | What is on it |
| --- | --- |
| **Main Toolbar** | Open Show Directory, New Sequence, Open Sequence, Save, Save As, Render All |
| **Play Toolbar** | Play, Pause, Stop, First Frame, Last Frame, Replay Section, Output To Lights |
| **Windows Toolbar** | Opens and closes the [windows](windows.md) of the Sequencer tab |
| **Paste Toolbar** | Paste By Time, Paste By Cell |
| **View Toolbar** | Zoom In, Zoom Out, Sequence Settings |
| **Effects Toolbar** | The effects, to drag onto the grid |
| **Tools Toolbar** | Test, Check Sequence, Package Sequence, Batch Render, FPP Connect, Bulk Controller Upload, View Log |
| **AC Toolbar** | Draws effects for AC lights, see [below](#ac-lights-toolbar) |

You can drag a toolbar to another place by its left edge. To choose which effects are on the Effects toolbar, and their order, see [Toolbars](../file/settings/toolbars.md) in the preferences.

### Reset Toolbars

**View > Toolbars > Reset Toolbars** puts the toolbars back in their default places the next time xLights is started. You must restart xLights for it to take effect.

### AC Lights Toolbar

This toolbar is shown by default. If you do not see it, select **View > Toolbars > AC Toolbar**. At first it has only one button, **AC mode**.

![AC toolbar with AC mode off](<../../../.gitbook/assets/view-ac-toolbar-off.png>)

The AC toolbar allows you to add On, Off, Shimmer, Twinkle, and ramp effects in bulk, similar to LOR. Click **AC mode** to turn it on and show the tools. You need an open sequence, and a selected timing track with timing marks, because you can only place effects between the marks.

![AC toolbar with AC mode on](<../../../.gitbook/assets/view-ac-toolbar-on.png>)

Select an effect, using the On effect in this example, then click and drag over the rows and the times you want to fill.

![Dragging a box over 5 columns and 4 rows of the grid](<../../../.gitbook/assets/view-ac-drag.png>)

The effects are placed in the selected area.

![The same rows filled with On effects](<../../../.gitbook/assets/view-ac-result.png>)

| Tool | Key | What it does |
| --- | --- | --- |
| **Select** | **Shift+L** | Selects cells without drawing |
| **Off** | **Delete** | Turns the lights off in the cells |
| **On** | **N** | Turns the lights on |
| **Shimmer** | **S** | Lights that shimmer |
| **Twinkle** | **K** | Lights that twinkle |
| **Intensity** | **I** | One brightness for the whole effect |
| **Ramp Up** | **U** | Gets brighter |
| **Ramp Down** | **D** | Gets dimmer |
| **Ramp Up/Down** | **A** | Gets brighter and then dimmer |
| Percentage lists | | The brightness, or the low and the high end of a ramp |
| **Fill** | **F** | Fills the gaps between effects, going from the brightness of one effect to that of the next |
| **Cascade** | **H** | Copies the effects of the row where you start to the other rows you drag over, each row moved a little further in time |
| **Foreground** | **G** | Draws only where there are effects already, and replaces them |
| **Background** | **B** | Draws only in the empty parts, and leaves the effects that are there |

{% hint style="warning" %}
While AC mode is on, the normal ways to edit effects on the grid do not work. Click **AC mode** again, or hide the AC toolbar, to go back to normal.
{% endhint %}

### Show AC Ramps

**View > Toolbars > Show AC Ramps** draws the start and end intensity of On and Twinkle effects on the grid, similar to LOR.

![A ramp up and a ramp down drawn on two effects in the grid](<../../../.gitbook/assets/view-ac-ramps.png>)

### Windows

{% content-ref url="windows.md" %}
[windows.md](windows.md)
{% endcontent-ref %}

### Perspectives

A perspective saves the location and size of the windows you use.

![Perspectives submenu with Save Current, Save As New, Edit/Load, Auto Save and three saved perspectives](<../../../.gitbook/assets/menu-view-perspectives.png>)

Particularly for dual monitor setups, it lets you move the preview and color windows away, giving you a bigger sequencer grid. **View > Perspectives > Save Current** stores the arrangement in the perspective you are using.

You can save multiple perspectives and recall them from this menu.

{% content-ref url="perspective-definition.md" %}
[perspective-definition.md](perspective-definition.md)
{% endcontent-ref %}

## View on the iPad

The iPad app has no toolbars to show or hide, no AC mode and no perspectives. Its **View** menu has these commands:

| Command | Keys |
| --- | --- |
| **Hide Preview**, **Show Preview** | **Cmd+1** |
| **Hide Inspector**, **Show Inspector** | **Cmd+2** |
| **Zoom In**, **Zoom Out** | **Cmd+=**, **Cmd+-** |
| **Zoom To…**: pick how much time fits on the screen, from about 10 minutes to half a second | |
| **Zoom To Play Marker**: when ticked, zooming keeps the play marker in its place. It is on by default. | |
| Detach or dock the House Preview and the Model Preview | |
| Open Effect, Colors, Blending or Buffer in a new window | **Option+Cmd+E**, **C**, **B** or **U** |
| **Dock All Windows**, **Reset Pane Sizes** | |
| **Edit Display Elements…** | **Shift+Cmd+D** |
| **Jukebox…** | |
