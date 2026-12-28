# Value Curves

## Value Curves

The Value Curves functionality changes the value of an effect setting over time, based on the type of value curve selected and the other settings of the curve. This is best explained via an example.

{% hint style="info" %}
**iPad:** Settings that can have a value curve show a small graph button beside the slider. Tap it to open the editor. See [Value Curves on the iPad](#value-curves-on-the-ipad) at the end of this page.
{% endhint %}

![Bars settings with the value curve buttons of Palette Rep and Cycles boxed](<../../.gitbook/assets/sequencer-value-curve-buttons.png>)

Consider the [Bars](../../effects/off/bars.md) effect. It has two settings, **Palette Rep** and **Cycles**, that can be adjusted using the sliders. In the picture they are set to 5 and 3. This means that the colors repeat 5 times across the model, and that the bars move across it 3 times during the effect. Both stay the same for the whole effect.

However, if you click on the value curve button next to either of these settings, you can make the value change during the effect. While a curve is on, its button shows the shape of the curve and the slider is greyed. Click the button again to turn the curve off and use the slider.

![Value Curve window with the Flat curve](<../../.gitbook/assets/sequencer-value-curve-flat.png>)

The **Flat** curve is the same as the slider: one value for the whole effect, set with **Level**. The levels are in the units of the setting, so for **Palette Rep** they go from 1 to 5.

The window only shows the sliders that the chosen curve uses. Open the **Curve** list to choose another one.

![Curve list opened](<../../.gitbook/assets/sequencer-value-curve-list.png>)

Select the **Ramp** curve. Set **Start level** to 1 and **End level** to 5. As the graph indicates, this will cause the setting to increase (ramp up) over time. The effect starts with the colors once across the model and ends with 5 repeats.

![Value Curve window with a Ramp curve from 1 to 5](<../../.gitbook/assets/sequencer-value-curve-ramp.png>)

Another type is the **Saw Tooth** curve. With **Cycles** at 2, the setting goes up from the start level to the end level and back down again, twice.

![Value Curve window with a Saw Tooth curve of two cycles](<../../.gitbook/assets/sequencer-value-curve-saw-tooth.png>)

### Types of Curves

| Curve | What the value does | Settings |
| --- | --- | --- |
| Flat | Stays the same. | Level |
| Ramp | Goes in a straight line from start to end. | Start level, End level |
| Ramp Up/Down | Goes to the mid level in the middle, and then to the end level. | Start level, Mid level, End level |
| Ramp Up/Down Hold | Goes to the mid level, stays there and goes back. | Start/end level, Mid level, Mid level time |
| Saw Tooth | Goes up and back down in straight lines. | Start level, End level, Cycles |
| Parabolic Down, Parabolic Up | Follows a parabola. | Slope, Vertical offset, Start level, End level |
| Logarithmic Up | Rises fast at first and then slower. | Rate, Vertical offset, Start level, End level |
| Logarithmic Down | Falls slowly at first and then faster. | Rate, Vertical offset, Start level, End level |
| Exponential Up, Exponential Down | Rises or falls slowly at first and then faster. | Rate, Vertical offset, Start level, End level |
| Sine | Goes up and down in waves. | Start, Amplitude, Cycles, Vertical offset |
| Abs Sine | A wave with its lower half folded up. | Start, Amplitude, Cycles, Vertical offset |
| Decaying Sine | A wave that gets smaller. | Start, Amplitude, Cycles, Vertical offset |
| Square | Jumps between two levels. | Start level, End level, Cycles |
| Random | Goes through random points. | Minimum, Maximum, Points |
| Music | Follows the loudness of the music. | Low, High, Gain |
| Inverted Music | Follows the music the other way around: loud is low. | Low, High, Gain |
| Music Trigger Fade | Jumps to **High** when the music is louder than **Trigger**, and then fades to **Low**. | Low, High, Trigger, Fade (in frames) |
| Timing Track Toggle | Starts at **Low** and switches between **Low** and **High** at each timing mark. | Low, High |
| Timing Track Fade Fixed | Jumps to **High** at each timing mark and fades to **Low** in the same number of frames each time. | Low, High, Frames |
| Timing Track Fade Proportional | Jumps to **High** at each timing mark and fades to **Low** in a part of the time to the next mark. | Low, High, Proportion |
| Custom | Follows the points you draw. | Cycles |

These are the other controls in the window:

| Option | Description |
| --- | --- |
| Reverse | Swaps the start and the end of the curve. |
| Flip | Turns the curve upside down. |
| Time offset | Shifts the curve in time (0 to 100, default 0). |
| Timing track | The timing track that the timing track curves use. You must choose one before you can click **OK**. |
| Label filter | Uses only the timing marks with this text in their label. Separate several with ; or leave it empty to use every mark. With **Regular expression** ticked, the text is a regular expression. |
| Audio track | The music that the music curves use: the main track or one of the other audio tracks of the sequence. |
| Wrap values | A value past the top or the bottom goes on from the other side instead of stopping there. |

A control that has no use for the chosen curve is greyed or not shown.

### Custom Curves

Custom value curves can also be created. Select **Custom** in the **Curve** list. Click on the graph to add a point and drag it as necessary. Double-click a point to type its value. **Delete** removes the selected point, and **Ctrl+Z** (**Cmd+Z** on a Mac) undoes the last change. The first and the last point can't be deleted.

A **Custom** curve has a **Cycles** control (1 to 10) that repeats the shape you have drawn across the effect, so you can replicate a pattern without having to draw it more than once. To move the points, **Cycles** must be 1 and **Time offset** must be 0.

### Load and Export

Value curves can be loaded and exported as a .xvc file with **Load...** and **Export...**. The files in your show folder and in its **valuecurves** folder are shown under **Presets**, together with the ones that come with xLights. xLights creates the **valuecurves** folder automatically. Click a preset to use it.

![Presets of the Value Curve window with Load and Export](<../../.gitbook/assets/sequencer-value-curve-presets.png>)

Hover over a preset to see its name.

### Using a Curve in More Places

* The **Value Curves** window (**View > Windows > Value Curves**, or **Alt+F12**) shows all the presets. Drag one onto a value curve button to use it there. Drag the first one, the delete icon, onto a button to turn the curve off.
* To give several effects the same curve, select them, right-click the value curve button and choose **Bulk Edit**. See [Bulk Edit](changing-an-effect/README.md#bulk-edit).

### Value Curves on the iPad

The editor has the same types of curves. Turn on **Active** to use the curve. Several sliders have other names than on the desktop, and some of the names don't fit what the slider does. Watch the graph at the top while you move them. For a **Custom** curve, tap an empty place in the graph to add a point and drag a point to move it. This works only while **Cycles** is 1.

**Copy** and **Paste** take a curve to another setting. **Load Preset…**, **Save As Preset…** and **Export…** use the same .xvc files as the desktop.

You can also press and hold a setting for **Edit Value Curve…**, **Copy Value Curve**, **Paste Value Curve** and, with several effects selected, **Apply Value Curve to N Other Selected**.
