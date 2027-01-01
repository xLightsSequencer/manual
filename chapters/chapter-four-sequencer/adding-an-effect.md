# Adding An Effect

## Adding an Effect

{% tabs %}
{% tab title="Windows" %}
1. Click a [timing track](timing-tracks.md) to make it active, so that the effect lines up with its marks.
2. Drag an effect from the Effects toolbar to the row of the model you want it on.
3. Release it between two timing marks. The effect fills the space between them.
{% endtab %}

{% tab title="Mac" %}
The same as on Windows.
{% endtab %}

{% tab title="iPad" %}
1. Tap an effect in the effects strip to pick it. Tap it again to let it go. The dice picks a random effect.
2. Tap an empty place in a row. The effect fills the space between two marks of the active timing track. Without marks it is 1 second long.
3. To set the length yourself, drag over an empty part of the row instead. Without marks, a double-tap fills the space between the neighboring effects.
{% endtab %}

{% tab title="Linux" %}
The same as on Windows.
{% endtab %}
{% endtabs %}

![Effects toolbar with the Bars effect marked](<../../.gitbook/assets/sequencer-effects-toolbar-bars.png>)

You can then drag each end of the effect to make it longer or shorter. The windows around the grid, such as **Effect Settings** and **Colors**, show the settings of the effect that is selected.

![Bars effect placed between two timing marks, with its settings in the Effect Settings window](<../../.gitbook/assets/sequencer-effect-dropped.png>)

If no timing track is active, or you release the effect where there are no marks, it is 1 second long. It is made shorter if there is less room between its neighbors.

If you drop an effect on top of another one, it takes the place of that effect. Undo brings the old one back.

{% hint style="success" %}
If a window you need isn't open, choose it in **View > Windows**. See [Windows](windows.md).
{% endhint %}

To change what the effect looks like, go on with [Changing An Effect](changing-an-effect/README.md). To let several effects play on one model at the same time, see [Layers](layers/README.md).

### Radial Effect Wheel

Double-click an empty area of the sequencer grid to open a wheel of effects around the pointer. Move the mouse out to the effect you want and click to add it there. Click **Cancel** in the center, or press **Esc**, to close the wheel without adding anything.

![Wheel of effects around the pointer, with Cancel in the center and page numbers](<../../.gitbook/assets/sequencer-effect-wheel.png>)

* The wheel shows the effects that have a [shortcut key](shortcuts.md), 18 at a time and 72 at most. Use the page numbers inside the wheel for the rest.
* If you double-click inside cells that you have selected, the effect fills them. Otherwise it fills the space between two marks of the active timing track, or 1 second from the pointer.
* The effect never covers its neighbors.
* The wheel is not shown on a timing track, or while AC mode is on.

The wheel is in the desktop version only.

### Other ways to add an effect

On the desktop you can also add effects in these ways.

* **Press a key.** Many effects have a shortcut key. See [Shortcuts](shortcuts.md).
* **Search by name.** Press **Ctrl+Shift+K** (**Cmd+Shift+K** on a Mac) for the [Command Palette](command-palette.md).
* **Drop a file.** Drag a picture, video or shader file from your computer to a row. xLights adds the matching effect with that file.
* **Use a preset.** Right-click the grid and choose **Effect Presets**.
* **Let xLights choose.** Select some cells, right-click and choose **Create Random Effects**.

{% hint style="info" %}
**iPad:** you can also drop a file on a row.
{% endhint %}
