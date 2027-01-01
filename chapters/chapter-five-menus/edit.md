# Edit

## Edit

From the Edit menu, you can undo and redo changes, and cut, copy and paste effects. It also has commands that change many effects at once: shift them in time, replace a color, and manage effect symbols.

As an example, when on the sequencer grid, you can click an effect to select it, click **Edit** and then **Copy**. Click where you want the copy to be, and then click **Edit** and **Paste**.

![Edit menu with Undo, Redo, Cut, Copy, Paste, the Shift commands, Color Replace and the effect symbol commands](<../../.gitbook/assets/menu-edit.png>)

| Command | Windows, Linux | Mac | iPad with a keyboard |
| --- | --- | --- | --- |
| Undo | **Ctrl+Z** | **Cmd+Z** | **Cmd+Z** |
| Redo | **Ctrl+Y** | **Cmd+Y** | **Shift+Cmd+Z** |
| Cut | **Ctrl+X** | **Cmd+X** | **Cmd+X** |
| Copy | **Ctrl+C** | **Cmd+C** | **Cmd+C** |
| Paste | **Ctrl+V** | **Cmd+V** | **Cmd+V** |

**Redo** reapplies the change you undid last.

### Shift Effects And Timing, Shift Effects, Shift Selected Effects

These options move the effects in a sequence earlier or later. This is useful if the effects do not line up with the music. This may be due to using a slightly different audio file, or because the lights react a little later than what you see in xLights.

| Command | What moves |
| --- | --- |
| **Shift Effects And Timing** | All effects and all timing marks. |
| **Shift Effects** | All effects. The timing marks stay where they are. |
| **Shift Selected Effects** | Only the effects and timing marks that are selected. An effect that would overlap an effect that isn't selected does not move. |

![Shift Effects window, asking for the number of milliseconds](<../../.gitbook/assets/edit-shift-effects.png>)

Enter the number in milliseconds. 1 second is equal to 1000 milliseconds. The window says that the number is rounded to the nearest timing interval, but xLights rounds it down to a whole number of timing intervals of the sequence. For example, with a timing of 50 ms, 120 becomes 100, and 40 moves nothing.

To shift the effects to the right (later), enter a positive number. To shift the effects to the left (earlier), enter a negative number.

{% hint style="warning" %}
Effects that are shifted to the left past the start of the sequence are cut off or deleted. Use **Edit > Undo** if that is not what you wanted. Locked effects do not move.
{% endhint %}

### Color Replace

Replaces one color with another in many effects at once.

1. To change only some effects, select them first.
2. Select **Edit > Color Replace**. The **Replace Color** window opens.
3. In the **Replace** list, pick the color you want to get rid of. The list has the colors and color curves used in the rows shown in the sequencer.
4. Click the box next to **With** and pick the new color. Click **Color Curve...** if you want a color curve instead.
5. Tick **Selected effects only** to leave all other effects alone.
6. Click **Replace**. xLights tells you how many colors it replaced. The window stays open, so you can replace the next color. Click **Close** when you are done.

The lights do not change until the effects are rendered again. Select [**Render All**](../chapter-four-sequencer/render-all.md) afterward. You can undo the replacement in one step.

### Effect Symbol Library...

An effect symbol is a set of effect settings with a name. All effects that are linked to a symbol change together when you edit one of them. The library lists the symbols in the open sequence, with the type of effect and the number of linked effects.

* **Rename...** gives the symbol another name.
* **Delete** removes the symbol. The linked effects keep their settings and become ordinary effects.

To make a symbol, right-click an effect in the sequencer and select **Create Symbol from Effect...**.

{% content-ref url="../chapter-four-sequencer/effect-symbols.md" %}
[effect-symbols.md](../chapter-four-sequencer/effect-symbols.md)
{% endcontent-ref %}

### Convert All Symbols to Effects

Turns every linked effect into an ordinary effect and removes the symbols from the sequence. The effects look the same as before. Use this before you give the sequence to someone with an older version of xLights that does not know symbols.

## Edit on the iPad

The iPad has an **Edit** menu in the menu bar. Undo, redo, cut, copy and paste are the same. The rest differs:

* **Paste at Original Time** (**Option+Cmd+V**), **Duplicate** (**Cmd+D**), **Select All** (**Cmd+A**), **Delete** and **Clear Selection** (**Esc**) are in this menu.
* **Lock Effect** (**L**) and **Unlock Effect** (**U**) protect an effect from changes.
* **Shift Effects…**, **Shift Effects And Timing…** and **Shift Selected Effects…** open one window. Type the milliseconds under **Offset**, check what moves under **Apply To**, and tap **Apply**.
* **Color Replace…** replaces a color. Pick the **Existing colour** and the color to **Replace with**, and tap **Replace**. Turn on **Selected effects only** to leave all other effects alone.
* **Find / Replace…** (**Cmd+F**) searches the labels of timing marks, such as the words of the lyrics.
* **Effect Presets…** (**Shift+Cmd+P**) opens the presets. You can also touch and hold an effect and select **Manage Presets…**.
* **Command Palette…** (**Shift+Cmd+K**) is in this menu, not in the Help menu.
* **Effect Symbols…** is in the **Tools** menu.
