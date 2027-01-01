# Changing An Effect

## Changing an Effect

{% hint style="info" %}
**iPad:** Tap an effect to select it. Its settings are in the panel on the right, on the tabs **Effect**, **Colors**, **Blending** and **Buffer**. Most of the commands on this page are in the menu you get by pressing and holding the effect. See [Working on the iPad](#working-on-the-ipad) at the end of this page.
{% endhint %}

### Changing Effect Setting

To change an effect's settings, select the effect in the sequencer timeline and open the **Effect Settings** window with its button in the top toolbar. You can also press **Ctrl+F1** (**Cmd+F1** on a Mac), or choose **View > Windows > Effect Settings**.

![Effect Settings button on the windows toolbar](<../../../.gitbook/assets/sequencer-effect-settings-button.png>)

![Effect Settings window for a Pinwheel effect, floating over the sequencer grid](<../../../.gitbook/assets/sequencer-effect-settings-window.png>)

Each effect type has its own settings. The window shows the settings of the selected effect. If multiple effects are selected, it shows the settings of the first effect.

The **Update** button (**F5**) changes the settings of **all** the selected effects to the values now shown in the window. With more than one effect selected it first asks "Are you sure you want to change the settings on all selected effects?". To change just one setting across multiple effects, use the [Bulk Edit](#bulk-edit) option described below.

The button with the dice gives the effect random colors and settings. Settings with a closed padlock keep their value.

See the Effects section for more information on the individual effect settings.

{% content-ref url="../../../effects/off/" %}
[off](../../../effects/off/)
{% endcontent-ref %}

### Changing Color Settings

From the **Colors** window, you can change the colors that apply to the effect, as well as the sparkles, brightness and contrast. How effects use the colors is defined by the effect.

![The Colors window](<../../../.gitbook/assets/sequencer-colors-panel.png>)

{% content-ref url="changing-color-settings.md" %}
[changing-color-settings.md](changing-color-settings.md)
{% endcontent-ref %}

### Moving and Stretching effects

Select an effect and drag it by its middle to move it left or right. You don't need an active timing track. Drag it to another row to move it to another model or layer.

You can also use the keyboard:

| Key | What it does |
| --- | --- |
| **Left** / **Right** | Moves the selected effects by one frame. |
| **Up** / **Down** | Moves the selected effects to the next free row, past rows where another effect is in the way. |
| **Ctrl+Left** / **Ctrl+Right** (**Cmd** on a Mac) | Moves the selected effect to the previous or next mark of the active timing track, past effects that are in the way. Without an active timing track the effect moves until it touches its neighbor. |
| **Ctrl+Shift+Left** / **Ctrl+Shift+Right** (**Cmd+Shift** on a Mac) | Makes the effect longer or shorter instead of moving it. |

If a range of cells is selected, the arrow keys move that range, and with **Shift** they make it larger or smaller.

To move several effects, select them and drag any one of them, or use the arrow keys. Click on the first effect, then hold down **Ctrl** (**Cmd** on a Mac) and click on the other effects to select them. The grid scrolls as needed to keep the moved effects in view.

To change the length of an effect, drag one of its edges.

{% hint style="success" %}
Select effects on several rows, hold **Alt** (**Option** on a Mac) and drag an outer edge of the selection, most commonly the bottom right corner. The effects move in steps, which gives a chase effect. If you drag a right edge, the bottom row moves the most and the top row stays. If you drag a left edge, it is the other way round. To change the length of the effects in steps instead, draw the selection box over less than half of each effect. You may need to use **Toggle Nodes** to see the nodes, so that you can stretch the effects on them.
{% endhint %}

{% hint style="success" %}
A simple way to do a chase effect is to select a block of cells and press **d** for a fade down or **u** for a fade up. If you then need to adjust it, drag the end line.
{% endhint %}

To type exact times, right-click the effect and choose **Timing**. The **Effect Timing** window has **Start (ms)**, **Duration (ms)** and **End (ms)**. If the new times overlap another effect on the same layer, it says so and you can't click **OK**.

### Dragging Effects with the Mouse

While you drag, a "ghost" outline follows the cursor to show where the effect (or effects) will land when you release the mouse button. The status bar shows the start, the end and the duration. Near the edge of the grid, the grid scrolls.

These keys change what the drag does. You can press or release them while you drag.

| Key | What it does |
| --- | --- |
| **Alt** (**Option** on a Mac) | Makes a copy. The ghosts are green. |
| **Shift** | Locks the time, so that the effects only move to other rows. |
| **Ctrl** (**Cmd** on a Mac) | Turns snapping to the timing marks on for this drag, or off if it is on. Press it after you start to drag, because **Ctrl** and a click changes the selection. |
| **Esc** | Cancels the move. The effects stay where they were. |

Snapping needs an active timing track. To have it on all the time, tick **Snap to Timing Marks** in **Preferences > [Effects Grid](../../chapter-five-menus/file/settings/effects-grid.md)**.

When you run a dragged effect up against a neighboring effect, it stops flush against that neighbor, making it easy to butt effects together. If you go on, the cursor changes to a no-entry sign and nothing moves when you let go. The effects stay selected after the drop.

When dragging several effects at once, only the ghost outlines that would collide with an existing effect turn red, so you can see exactly which effects are blocked.

{% hint style="success" %}
A single click on an effect just selects it. Clicking will not accidentally resize the effect. Grab one of its edges to change its duration.
{% endhint %}

### Fade In and Fade Out

You can set an effect's fade in and fade out directly on the grid. Hold the **Shift** key and drag the left edge of an effect inwards to create a fade in, or drag the right edge inwards to create a fade out.

A green bar at the top of the effect shows the fade in and a red bar shows the fade out. Where they overlap the bar is yellow. Each bar ends in a small diamond. Drag the diamond to change the fade. You don't need **Shift** for that.

Press **Shift+U** to give the selected effects a fade in of 1 second, or **Shift+D** for a fade out of 1 second.

If you see no bars, tick **Display Transition Marks** in **Preferences > Effects Grid**. The type of fade is set in the [Layer Blending](../layers/layer-blending.md) window.

### Aligning effects

In order to align several effects to the same start or end times, drag a box around all the effects you want to align and then hold down **Shift** and click the middle of the effect you want to be the reference. Then right-click and select **Alignment**. In the example below, the start times of three effects have been aligned to the start of the Bars effect just below them.

![Three effects with different start times above a Bars effect](<../../../.gitbook/assets/sequencer-align-before.png>)

![Right-click menu of an effect with the Alignment submenu open](<../../../.gitbook/assets/sequencer-align-menu.png>)

![The same effects after Align Start Times](<../../../.gitbook/assets/sequencer-align-after.png>)

You can even select a timing effect as the reference and it will align to that timing effect.

| Option | Description |
| --- | --- |
| Align Start Times | The start of each effect goes to the start of the reference. The end stays, so the length changes. |
| Align End Times | The end of each effect goes to the end of the reference. The start stays, so the length changes. |
| Align Both Times | Each effect gets the start and the end of the reference. |
| Align Centerpoints | The center of each effect goes to the center of the reference. |
| Align Match Duration | Each effect gets the length of the reference. The start stays. |
| Shift Align Start Times | Moves each effect to the start of the reference without changing its length. |
| Shift Align End Times | Moves each effect to the end of the reference without changing its length. |
| Align To Closest Timing Mark | Puts the start and the end of each effect on the nearest mark of the active timing track. This also works on one effect. |
| Close Gap | See [Close Gaps](#close-gaps). |

Except for **Align To Closest Timing Mark**, these need two or more selected effects. Locked effects are left alone.

### Copy, Paste, Delete Effects

In order to copy and paste an effect, select the individual effect, right-click and then select **Copy**. Click where you want the effect to be copied to, right-click and select **Paste**. You can also press **Ctrl+C** and **Ctrl+V** (**Cmd+C** and **Cmd+V** on a Mac) to copy and paste the effect.

In order to copy and paste a range of effects, use the cursor to highlight and select a range of cells. Then copy, followed by paste.

You can paste what is in the buffer (after a copy) to multiple locations, by clicking each new location and pasting the copied data there.

![Paste By Time and Paste By Cell buttons on the toolbar](<../../../.gitbook/assets/sequencer-paste-mode-buttons.png>)

There are two modes for copying and pasting effects: **Paste By Time** or **Paste By Cell**.

You can select, or change the mode by clicking on one of the two icons.

**Paste By Time** is the most common option. You do not need to have a timing track active. It copies the effects, not the grid cells. The first effect from the highlighted range is pasted at the selected grid location, and the others follow it.

**Paste By Cell** works using timing tracks. A timing track must be active when you copy, so that the cells to be copied can be determined from it, and also when you paste. If it was not active when you copied, xLights tells you that you can only use Paste By Time with this data. You can use this option to copy timings/timing data (such as the phonemes used for singing faces).

You can use this option to paste effects to cells of a different size to the cells you copied from. If the source cell was a full cell, then the target cells will be filled. If the source cell was ½ filled, then the target cell will also be ½ filled, i.e. it will be pasted to the same proportion as the source cell.

![Two effects in the source cells, one filling a cell and one filling half](<../../../.gitbook/assets/sequencer-paste-by-cell-source.png>)

![The same effects pasted by cell into cells of another length](<../../../.gitbook/assets/sequencer-paste-by-cell-result.png>)

Examples

1. You copy a single effect, select a target cell and paste in **Paste By Time** mode. The effect is pasted with the original duration. So if the original duration was 2 seconds, then two seconds will be pasted in the target irrespective of the length of the cells.
2. You copy a single effect, select a target cell and paste in **Paste By Cell** mode. The effect is pasted to fit within the target cell based on a percentage.

If it was 100% of the source cell, then the full target cell will be covered.

If it was 50% of the source cell, then 50% of the target cell will be covered.

{% hint style="info" %}
**Preferences > Effects Grid > Paste As** sets where effects from several layers go. **Relative** (the default) pastes them at the selected position. **Layers** keeps the layers they were copied from.
{% endhint %}

{% hint style="success" %}
Effects can also be pasted back at the exact times they were copied from. This is handy for copying effects from one model to another while keeping them perfectly time-aligned with the original. On the desktop, copy and paste from the row name, as described under [Right Click Options](#right-click-options). On the iPad, choose **Paste at Original Time**.
{% endhint %}

You can delete an effect by selecting the effect in the grid and pressing **Delete** or **Backspace** on your keyboard. **Ctrl+X** (**Cmd+X** on a Mac) cuts it: the effect is removed and can be pasted somewhere else.

{% hint style="success" %}
In order to delete multiple effects, use the left mouse button to highlight a range of cells and then press **Delete**. You can also right-click on an effect and choose **Delete**.
{% endhint %}

On Windows, **Ctrl+Insert** copies, **Shift+Insert** pastes and **Shift+Delete** cuts as well.

### Duplicate and Fill Region

To repeat one effect along the row, right-click it and choose **Duplicate**.

| Option | Description |
| --- | --- |
| Copies | How many copies to make (1 to 100, default 1). |
| Gap before each copy (effect lengths) | The space before each copy, as a multiple of the length of the effect (0 to 100, default 0). |
| Gap before each copy (timing cells) | Shown in **Paste By Cell** mode instead of the row above. The number of cells of the timing track to leave empty before each copy. |
| Keep the length of the effect | Shown in **Paste By Cell** mode. Otherwise each copy fills its timing cell. |

Copies that would overlap another effect are left out.

**Fill Region from Timing Marks** copies the selected effect to every mark of the active timing track in the same part of the song. It needs an active timing track and [Song Structure Regions](../song-structure-regions.md). The copies keep the length of the effect, are cut off at the end of the region and skip places that are already taken.

## Right Click Options

### On an effect

Right-click an effect for these commands. The commands not listed here have their own part on this page.

| Option | Description |
| --- | --- |
| Create Timing | Adds a mark to the active timing track for each selected effect, as long as the effect. Places that already have a mark are left alone. |
| Reset Effect | Puts all settings of the effect back to their defaults. |
| Description | Lets you write a note that stays with the effect. |
| Lock / Unlock | A locked effect can't be moved, resized or deleted. The keys are **Ctrl+L** and **Ctrl+U** (**Cmd+L** and **Cmd+U** on a Mac). |
| Disable Render / Enable Render | A disabled effect stays on the grid but doesn't light anything. |
| Find Possible Source Effects | Only on the row of a node. Lists the effects that may light this node at the place you clicked, in the [Find Effect Data](../../chapter-five-menus/view/windows.md#find-effect-data) window. |
| Create Symbol from Effect... / Link to Symbol / Unlink from Symbol | Lets several effects share the same settings. See [Effect Symbols](../effect-symbols.md). |
| Effect Presets | Opens the saved effects. See [Effect Presets](../effect-presets.md). |

### Model - Copy

You can copy the effects of an entire model/group and paste it to another model/group.

Highlight the model name, right-click and select **Model > Copy Effects** to copy all the effects of the model.

![Row names with the name of a group of three layers boxed](<../../../.gitbook/assets/sequencer-model-name-layers.png>)

![Row name menu with Model > Copy Effects highlighted](<../../../.gitbook/assets/sequencer-model-copy-effects.png>)

**Copy Effects incl SubModels** also takes the effects of the submodels. **Copy Layers/SubModels to Models** copies to several other models in one go.

### Model - Paste

Then select the model name you want to paste the effects to (in the same sequence or another sequence), right-click the model name and select **Model > Paste Effects**. If that model already has effects, xLights asks whether to erase them first. The data copied remains in the clipboard. The paste does not have to be immediately after the copy.

![Row name menu with Model > Paste Effects highlighted](<../../../.gitbook/assets/sequencer-model-paste-effects.png>)

The same menu also has **Select Effects**, **Cut Effects** and **Delete Effects**, commands to delete only the effects on submodels, strands or nodes, and **Disable Render**, which stops the whole model from rendering.

### Row - Copy

You can copy the effects of an entire row/layer and paste it to another row/layer.

Highlight the row/layer name, right-click and select **Row > Copy Effects** to copy the entire row of effects.

![Row name menu with Row > Copy Effects boxed](<../../../.gitbook/assets/sequencer-row-copy-effects.png>)

### Row - Paste

You then paste the effects from the entire row/layer by right-clicking on the row name and selecting **Row > Paste Effects**. The effects keep their original times.

![Row name menu with Row > Paste Effects boxed](<../../../.gitbook/assets/sequencer-row-paste-effects.png>)

### Undo Effect

Many, but not all, effect actions can be undone by right-clicking on the grid and selecting the undo action, i.e. undo effect move or undo delete.

You can also use the shortcut key **Ctrl+Z** (**Cmd+Z** on a Mac). You can repeat it to undo several actions one after another. **Redo** is in the same menu.

### Selecting Multiple Effects

In order to select a group of effects, press the left mouse button on an empty place and drag a box over the effects. The color of the cells changes, and the lines of the selected effects change color too. The default is light purple. You can change it in **Preferences > [Colors](../../chapter-five-menus/file/settings/color-manager.md)**.

![Two effects selected with a box](<../../../.gitbook/assets/sequencer-selected-effects.png>)

Hold **Ctrl** (**Cmd** on a Mac) while you drag the box to add to the selection. **Ctrl** and a click adds one effect or takes it out.

What a drag does depends on the cursor:

| Cursor | What a drag does |
| --- | --- |
| Normal arrow | Draws a selection box. You get this cursor on empty cells, and on an effect between its middle and its edges. |
| Hand ![Hand cursor over the middle of an effect](<../../../.gitbook/assets/base64ad3150adf33809de.png>) | Moves the effect. |
| Two arrows | Changes the length of the effect. An effect that touches this edge changes with it. |
| Pointing finger ![Pointing finger cursor just inside a shared edge](<../../../.gitbook/assets/base6441800d4872eb0369.png>) | Changes the length of this effect only, and not of the effect that touches it. |

You may need to zoom in to be able to see and select the required effects.

### Bulk Edit

After selecting multiple effects, you can change an individual setting across all the selected effects. Right-click on the setting to change and select **Bulk Edit**.

![Bulk Edit in the right-click menu of the Speed slider](<../../../.gitbook/assets/sequencer-bulk-edit-menu.png>)

A separate window will appear, allowing you to change the setting.

![Bulk Edit window for the Speed setting](<../../../.gitbook/assets/sequencer-bulk-edit-window.png>)

After clicking **OK**, all the selected effects will be changed to the new setting value.

Bulk Edit works on most kinds of settings:

* Sliders, text, lists, colors, fonts and value curve buttons have **Bulk Edit**.
* Check boxes have **Bulk Edit > Checked** and **Bulk Edit > Unchecked**.
* File settings have **Bulk Edit Filename**, **Bulk Edit Path** and **Bulk Edit Show Folder**.

{% hint style="info" %}
If effects of different types are selected, Bulk Edit in the **Effect Settings** window only changes the effects of the type displayed there. In the **Colors**, **Layer Settings** and **Layer Blending** windows it changes all the selected effects.
{% endhint %}

### Create Random Effects

Select and highlight an area on the effects grid. Right-click and select the **Create Random Effects** option. Effects will be randomly selected (along with different colors and options) and created in the area highlighted, each between consecutive timing marks. If no timing marks are active, then a default time length will be used for each effect. Use the shortcut key **Shift+R** to achieve the same result. The effects used by Create Random Effects can be set in **Preferences**, on the **Random Effects** page.

![Selecting cells in two rows, choosing Create Random Effects in the right-click menu, and the new effects between the timing marks](<../../../.gitbook/assets/sequencer-create-random-effects.gif>)

### Close Gaps

Select two or more effects on the same row, right-click and choose **Alignment > Close Gap**. The effects move toward the effect you clicked last until there is no empty space between them. Their lengths don't change.

### Split Effects

Right-click an effect and choose **Split** to divide it into two effects at the place you clicked. If several effects are selected, each one is split in its middle. Locked effects are not split.

## Working on the iPad

| To do this | On the iPad |
| --- | --- |
| Move an effect or change its length | Tap it, then drag its middle or one of its edges. |
| Set a fade | Drag the handles in the strip at the top of the selected effect. |
| Select several effects | Hold two fingers on the grid for a moment, then drag a box. With a keyboard, **Cmd** and a tap adds an effect. |
| Change all selected effects | Change the settings, then tap the button with the arrows (**Update All**) in the bar that shows how many effects are selected. |
| Change one setting on all selected effects | Press and hold the setting and choose **Apply to N Other Selected**. For a switch, choose **Set Checked on N Other Selected** or **Set Unchecked on N Other Selected**. |
| Put an effect back to its defaults | **Reset to Defaults** in the "…" menu at the top of the settings. |
| Cut, copy, paste, split, lock, disable or delete | Press and hold the effect. **Paste Here** pastes at the start of that effect, or at the place you pressed if it is empty. **Paste at Original Time** uses the times of the copied effects. **Split at Play Marker** splits at the play position. |
| Lock, disable or delete several effects | Select them, then press and hold one of them. That menu has no cut, copy, paste or split. |
| Choose how to paste | **Paste Mode** in the menu above the row names: **By Time** or **By Cell**. The iPad starts with **By Cell**. |
| Type exact times | Press and hold the effect and choose **Edit Timing…**. The times are in seconds. |
| Align effects or close gaps | Select the effects, then press and hold one of them. |
| Create random effects | Select a range, press and hold an empty place in it and choose **Create Random Effects**. |
| Copy a whole model or row | Press and hold the row name. |

With a keyboard you can also use **Cmd+X**, **Cmd+C**, **Cmd+V** and **Cmd+Z**, **Cmd+D** to duplicate, **Option+Cmd+V** to paste at the original time, **L** and **U** to lock and unlock, and **Option+Left** or **Option+Right** to move an effect by one frame. **Cmd+X** and **Cmd+C** take all the selected effects.
