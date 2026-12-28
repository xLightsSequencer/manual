# Effects Grid

## Effects Grid

![The Effects Grid page of Preferences](<../../../../.gitbook/assets/prefs-effects-grid.png>)

{% hint style="info" %}
**iPad:** These settings are in the menu above the row names in the sequencer, which shows the name of the current view: **Snap to Timing Marks**, **Timing Play on Double-Tap**, **Effect Backgrounds**, **Transition Marks**, **Alternate Timing Format**, **Hide Color Update Warning**, **Grid Spacing** and the waveform height. **Bell on Render Completion** is in **Settings > Rendering**. The iPad has no setting for node values, the group effect indicator, the playhead mode or **Paste As**. (**Paste Mode** in that menu is the choice between pasting by time and by cell.)
{% endhint %}

## Appearance

### Spacing

This function enables you to change the size (i.e. the height of each row) of the sequencer grid.

Five options are available: Extra Small, Small (the default), Medium, Large, Extra Large.

![The Spacing list](<../../../../.gitbook/assets/prefs-grid-spacing.png>)

![Grid Spacing Small](<../../../../.gitbook/assets/prefs-grid-spacing-small.png>)

![Grid Spacing Extra Large](<../../../../.gitbook/assets/prefs-grid-spacing-extra-large.png>)

### Effect Backgrounds

![The Effect Backgrounds check box](<../../../../.gitbook/assets/prefs-grid-effect-backgrounds.png>)

When an effect such as the Morph effect is placed between timing marks (as an example over several seconds long), the grid shows a representation of the color changes over time for that effect. This is on by default.

If unchecked, then the effect on the sequencer grid will only show the generic effect icon and not the colors. Not all effects have this difference.

![Effect Backgrounds on](<../../../../.gitbook/assets/prefs-grid-backgrounds-on.png>)

![Effect Backgrounds off](<../../../../.gitbook/assets/prefs-grid-backgrounds-off.png>)

### Node Values

![The Node Values check box](<../../../../.gitbook/assets/prefs-grid-node-values.png>)

Shows the rendered colors in the node rows, when a model is expanded down to its nodes. It is on by default.

Turning it off makes the grid draw faster and is recommended where effects are only being dropped at the model level. The value can be turned back on as required.

![Grid Node Values On](<../../../../.gitbook/assets/prefs-grid-node-values-on.png>)

![Grid Node Values Off](<../../../../.gitbook/assets/prefs-grid-node-values-off.png>)

### Group Effect Indicator

A row heading has a colored bar at its right edge when there are effects on that model or group. With this setting on, the heading of a group also gets the bar when a model in the group has effects but is not in the current view, so you can find effects that are otherwise hidden. It is on by default.

### Display Transition Marks

![The Display Transition Marks check box](<../../../../.gitbook/assets/prefs-grid-transition-marks.png>)

If checked, color bars are displayed on each effect to represent transitions. Green is the fade in, red is the fade out, and yellow is where the two overlap. It is on by default.

![Effects with green fade in and red fade out bars](<../../../../.gitbook/assets/prefs-grid-transition-bars.png>)

### Small Waveform

![The Small Waveform check box](<../../../../.gitbook/assets/prefs-grid-small-waveform.png>)

When Enabled, the audio waveform will appear smaller on the screen. This is designed for screens with lower resolutions.

![Small Waveform](<../../../../.gitbook/assets/prefs-grid-waveform-small.png>)

![Normal Waveform](<../../../../.gitbook/assets/prefs-grid-waveform-normal.png>)

### Show Alternate Timing Format

Shows times in the sequencer in seconds only, without minutes. For example, 1:05.250 becomes 65.250. It is off by default.

## Editing

### Double Click Mode

![The Double Click Mode list](<../../../../.gitbook/assets/prefs-grid-double-click-mode.png>)

When "Play Timing" (the default) is selected and you double-click a timing mark, xLights will play the sequence for that timing mark interval. If "Edit Text" is selected, a box to enter the label appears. Use it to input lyrics for singing faces or states for the State effect. Hold down the Shift key while you double-click to do the opposite.

![The box to enter the label of a timing mark](<../../../../.gitbook/assets/prefs-grid-edit-label.png>)

The labels of a fixed timing track cannot be edited until you convert it to a variable one.

### Playhead Mode

Sets what a click on the timeline does.

| Mode | What it does |
| --- | --- |
| **Click Plays** (the default) | A click on the time ruler plays from that point. A click on the waveform only sets where to start. **Space** stops playback. |
| **Click Moves Playhead** | A click on the ruler or the waveform moves the playhead there and shows that frame. If the sequence is playing, it pauses. When you stop with **Space**, the playhead goes back to where playback started. |

In both modes, drag along the ruler to play that range.

### Paste As

Sets where pasted effects go. **Relative** (the default) pastes them starting at the selected position. **Layers** keeps the layers they were copied from. If you need the other way now and then, set a shortcut for **ALTERNATE_PASTE** in the key bindings. It pastes once with the opposite setting.

### Snap to Timing Marks

![The Snap to Timing Marks check box](<../../../../.gitbook/assets/prefs-grid-snap-to-timing.png>)

If checked, when moving or resizing an effect this will snap the effect beginning and/or endpoint to the closest timing mark of the active timing track if you drag it close enough (approx 10 pixels on your monitor). It is off by default. Hold **Ctrl** (**Cmd** on a Mac) while you drag to do the opposite of this setting.

## Alerts

### Hide Color Update Warning

When more than one effect is selected and you change a color, xLights asks if you want to change the colors on all of them. Tick this to stop the question.

### Bell on render completion or error

Play an annoying bell sound when a render finishes or fails. It is off by default.
