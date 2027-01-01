---
description: This page lists the shortcuts that can be used from your keyboard in xLights.
---

# Keyboard Shortcuts

A list of keyboard shortcuts is also available by selecting **Help > Key Bindings** within xLights (**Help > Key Bindings…** on the iPad). To change the shortcuts, select **File > Key bindings**. See [Shortcuts](../chapters/chapter-four-sequencer/shortcuts.md#changing-the-shortcuts) for how to do this.

![File menu with Key bindings highlighted](<../.gitbook/assets/sequencer-file-key-bindings.png>)

The following are the default keyboard shortcuts. A dash means that there is no shortcut on that system. The iPad column is for an iPad with a keyboard connected.

{% hint style="info" %}
On a Mac, **Cmd** takes the place of Ctrl and **Option** takes the place of Alt. If the top row of your Mac keyboard controls brightness and sound, hold **Fn** for the F keys. On keyboards without the keys, **Fn** with the left or right arrow is Home or End, and **Fn** with the up or down arrow is Page Up or Page Down.

In the iPad column, **⌘** is Command, **⇧** is Shift, **⌥** is Option and **⌃** is Control.
{% endhint %}

{% hint style="warning" %}
A capital letter means that you hold **Shift**. **Shift+S** and **s** are two different shortcuts. Caps Lock makes no difference. If a key does nothing in the sequencer, press **F12** to put the focus back on the grid.
{% endhint %}

{% hint style="warning" %}
If your shortcuts no longer work as intended, you can go back to the default settings:

* Close xLights
* Go into your show folder and delete the xlights\_keybindings.xml file
* Delete the copy of the same file in the [xLights settings folder](../chapters/chapter-three-installation/platform-differences.md#where-settings-and-logs-are-kept)
* Restart xLights

xLights keeps the file in both places, and **File > Preferences > Other > Use Key Bindings From** sets which one it reads. Delete both to be sure. Shortcuts that you added yourself are lost.
{% endhint %}

## General

These work on every tab.

| Windows and Linux | Mac | iPad | What it does |
| --- | --- | --- | --- |
| **F1** | **F1** | - | Opens the help for the current tab |
| **F9** | **F9** | - | [Select Show Folder](../chapters/chapter-two-quick-start-guide/defining-the-show-directory.md) |
| **F10** | **F10** | - | Backup |
| **F11** | **F11** | - | Alternate Backup |
| **F12** | **F12** | - | Puts the focus on the sequencer grid. Only on the Sequencer tab |
| **Ctrl+N** | **Cmd+N** | - | New Sequence |
| **Ctrl+O** | **Cmd+O** | - | Open Sequence |
| **Ctrl+S** | **Cmd+S** | **⌘S** | Save (for the currently selected tab) |
| - | - | **⇧⌘S** | Save As |
| **Ctrl+W** | **Cmd+W** | **⌘W** | Close Sequence |
| **Ctrl+Z** | **Cmd+Z** | **⌘Z** | Undo |
| **Ctrl+Y** | **Cmd+Y** | **⇧⌘Z** | Redo. In the sequencer **Ctrl+Shift+Z** (**Cmd+Shift+Z** on a Mac) works too |
| **Ctrl+X** | **Cmd+X** | **⌘X** | Cut |
| **Ctrl+C** | **Cmd+C** | **⌘C** | Copy |
| **Ctrl+V** | **Cmd+V** | **⌘V** | Paste |
| **Ctrl+,** | **Cmd+,** | - | Preferences |
| **Ctrl+Shift+K** | **Cmd+Shift+K** | **⇧⌘K** | [Command Palette](../chapters/chapter-four-sequencer/command-palette.md) |
| **Alt+F4** | **Cmd+Q** | - | Quit or Close xLights |

{% hint style="info" %}
On Windows, **Ctrl+Insert** copies, **Shift+Insert** pastes and **Shift+Delete** cuts as well.
{% endhint %}

## Playback

| Windows and Linux | Mac | iPad | What it does |
| --- | --- | --- | --- |
| **Space** | **Space** | **Space** | Plays or stops. On the iPad it pauses. On the desktop, stopping goes back to where playback started if **Playhead Mode** in the [Effects Grid preferences](../chapters/chapter-five-menus/file/settings/effects-grid.md) is **Click Moves Playhead** |
| **Pause** | **Pause** | - | Pause playback. Pressing again will resume from that location |
| - | - | **⇧Space** | Replay Section |
| **Home** | **Home** | **Home** | Go to the start of the sequence |
| **End** | **End** | **End** | Go to the end of the sequence |
| **,** | **,** | **,** | Previous frame |
| **.** | **.** | **.** | Next frame |
| **Esc** | **Esc** | - | Cancel Render. While you move an effect with the mouse, it cancels the move instead |
| - | - | **⌘R** | Render All |
| - | - | **⇧⌘R** | Stops or restarts background rendering |

## Layout Tab

| Windows and Linux | Mac | iPad | What it does |
| --- | --- | --- | --- |
| **Arrow keys** | **Arrow keys** | **Arrow keys** | Move Model Left, Right, Up, Down |
| **Ctrl+L** | **Cmd+L** | - | Lock Model |
| **Ctrl+U** | **Cmd+U** | - | Unlock Model |
| **Ctrl+G** | **Cmd+G** | - | Creates a new group from the selected models |
| **Ctrl+A** | **Cmd+A** | - | Select All Models |
| **f** | **f** | - | Zooms to the selected models, or to the whole layout if nothing is selected |
| **Delete** | **Delete** | - | Delete highlighted model or 3D object |
| **Enter** | **Return** | **Return** | Finishes drawing a Poly Line |
| **Esc** | **Esc** | **Esc** | Finishes a Poly Line or stops drawing models |
| **Ctrl+F**, then a letter | **Cmd+F**, then a letter | - | Goes to the next model in the list that starts with this letter |
| **Ctrl+Shift+F**, then a letter | **Cmd+Shift+F**, then a letter | - | The same, with submodels and the models in groups |
| Mouse wheel click, or **Alt** + left mouse | Mouse wheel click, or **Option** + left mouse | - | Pan the layout (2D) |
| **Ctrl** + left mouse | **Cmd** + left mouse | - | Select Multiple Models |

{% hint style="success" %}
Models move faster while you hold down an arrow key. To turn this off, tick **File > Preferences > View > Disable key acceleration when held down**.
{% endhint %}

## Effects

These keys add an effect to the selected cells of the sequencer grid. They are the same on Windows, Mac and Linux. The iPad has no keys for adding effects.

| Windows, Mac and Linux | What it does |
| --- | --- |
| **b** | Insert Bars Effect |
| **c** | Insert Curtain Effect |
| **d** | Insert Ramp Down/Fade (On Effect which goes from 100% to 0%) |
| **f** | Insert Fire Effect |
| **Shift+F** | Insert Fan Effect |
| **g** | Insert Garlands Effect |
| **i** | Insert Circles Effect |
| **m** | Insert Morph Effect |
| **n** | Insert Snowflakes Effect |
| **o** (letter) | Insert On Effect (with constant 100% intensity) |
| **Shift+O** | Insert Off Effect |
| **p** | Insert Pinwheel Effect |
| **r** | Insert Ripple Effect |
| **Shift+R** | Insert a Random Effect |
| **Shift+S** | Insert Spirals Effect |
| **u** | Insert Ramp Up (On Effect which goes from 0% to 100%) |
| **w** | Insert Color Wash Effect |
| **x** | Insert Text Effect |
| **y** | Insert Butterfly Effect |

## Effect Manipulation

| Windows and Linux | Mac | iPad | What it does |
| --- | --- | --- | --- |
| **F5** | **F5** | - | Effect Update: applies the current settings to all selected effects |
| **Shift+U** | **Shift+U** | - | Sets a fade in of one second |
| **Shift+D** | **Shift+D** | - | Sets a fade out of one second |
| **Delete** or **Backspace** | **Delete** | **Delete** | Deletes the selected effects |
| **Ctrl+L** | **Cmd+L** | **L** | Lock Effect |
| **Ctrl+U** | **Cmd+U** | **U** | Unlock Effect |
| **Left**, **Right** | **Left**, **Right** | **⌥←**, **⌥→** | Moves the effect by one frame |
| - | - | **⌃←**, **⌃→** | Moves the effect by one millisecond |
| **Up**, **Down** | **Up**, **Down** | **⌥↑**, **⌥↓** | Moves the effect to the row above or below |
| **Ctrl+Left**, **Ctrl+Right** | **Cmd+Left**, **Cmd+Right** | **⌃Page Up**, **⌃Page Down** | Moves the effect to the previous or next timing mark |
| **Ctrl+Shift+Right** | **Cmd+Shift+Right** | - | Expand Effect to Next Timing Mark |
| **Ctrl+Shift+Left** | **Cmd+Shift+Left** | - | Expand Effect to Previous Timing Mark |
| - | - | **⇧←**, **⇧→** | Moves the end of the effect by one frame |
| - | - | **⇧⌘←**, **⇧⌘→** | Expands the effect to the previous or next effect |
| - | - | **⌘D** | Duplicates the effect |
| - | - | **⌥⌘V** | Pastes at the original time |
| - | - | **←**, **→**, **↑**, **↓** | Selects the previous or next effect, or the one above or below |
| - | - | **Tab**, **⇧Tab** | Selects the next or previous effect |

The keys that use timing marks need an active timing track. Without one, the effect moves or stretches until it meets the effect next to it. If cells are selected instead of an effect, **Shift** with an arrow key makes the selection larger or smaller.

## Sequence Grid

| Windows and Linux | Mac | iPad | What it does |
| --- | --- | --- | --- |
| **t** | **t** | **T** | Add timing mark at the play position |
| **s** | **s** | **S** | Split the timing mark at the play position |
| **+** | **+** | **⌘=** | Zoom in |
| **-** | **-** | **⌘-** | Zoom out |
| **Ctrl** + mouse wheel | **Cmd** + mouse wheel | - | Zoom in and out |
| **Ctrl+0** to **Ctrl+9** | **Cmd+0** to **Cmd+9** | **⌃0** to **⌃9** | Jump to Timeline Tag |
| **Ctrl+Shift+0** to **Ctrl+Shift+9** | **Cmd+Shift+0** to **Cmd+Shift+9** | - | Jump to 0%-90% through the song in the sequencer |
| - | - | **⌃⇧0** to **⌃⇧9** | Set a tag at the play marker |
| **Ctrl+.** (period) | **Cmd+.** | - | Mark Spot |
| **Ctrl+/** | **Cmd+/** | - | Return to Spot |
| **Ctrl+A** | **Cmd+A** | **⌘A** | Select All effects but no timing marks |
| **Ctrl+Alt+A** | **Cmd+Option+A** | - | Select All Effects and timing marks |
| - | - | **Esc** | Clears the selection |
| **Ctrl+Shift+I** | **Cmd+Shift+I** | **⇧I** | Insert Layer above |
| **Ctrl+Shift+A** | **Cmd+Shift+A** | **⇧A** | Insert Layer below |
| **Ctrl+Shift+X** | **Cmd+Shift+X** | **⇧X** | Toggle Element Expand (to show models in group, strands, nodes, etc) |
| **Page Up**, **Page Down** | **Page Up**, **Page Down** | - | Scrolls the rows |
| **Ctrl+Page Up**, **Ctrl+Page Down** | **Cmd+Page Up**, **Cmd+Page Down** | - | Goes to the first or last row |
| **Ctrl+F** | **Cmd+F** | - | Shows or hides the box to find a row |
| - | - | **⌘F** | Find / Replace |

## Sequence Toolbar Windows

These open the window, or close it when it is open.

| Windows and Linux | Mac | iPad | Window |
| --- | --- | --- | --- |
| **Ctrl+F1** | **Cmd+F1** | **⌘2** | Effect Settings. On the iPad, the inspector with all effect settings |
| **Ctrl+F2** | **Cmd+F2** | - | Colors |
| **Ctrl+F3** | **Cmd+F3** | - | Layer Settings |
| **Ctrl+F4** | **Cmd+F4** | - | Layer Blending |
| **Ctrl+F5** | **Cmd+F5** | **⌘1** | Model Preview. On the iPad, the preview |
| **Ctrl+F6** | **Cmd+F6** | - | House Preview |
| **Ctrl+F7** | **Cmd+F7** | **⇧⌘D** | Display Elements |
| **Ctrl+F8** | **Cmd+F8** | - | Effect Assist |
| **Ctrl+F9** | **Cmd+F9** | - | Effect Dropper (the bar with the effect icons) |
| **Ctrl+F10** | **Cmd+F10** | **⇧⌘P** | Effect Presets |
| **Ctrl+F11** | **Cmd+F11** | - | Search Effects |
| **Ctrl+F12** | **Cmd+F12** | - | Perspectives |
| **Ctrl+Alt+F8** | **Cmd+Option+F8** | - | Jukebox |
| **Alt+F11** | **Option+F11** | - | Color Dropper |
| **Alt+F12** | **Option+F12** | - | Value Curves |

On the iPad, **⌥⌘E**, **⌥⌘C**, **⌥⌘B** and **⌥⌘U** open the Effect, Colors, Blending and Buffer settings in a window of their own.

To change the size of the effect icons, use **File > Preferences > View > Effect Icon Size**.

## AC Mode

These keys work in the sequencer when the AC toolbar is switched on and cells of the grid are selected. They are the same on Windows, Mac and Linux. There is no AC mode on the iPad.

| Key | What it does |
| --- | --- |
| **L** | Select |
| **Delete** | Off |
| **N** | On |
| **S** | Shimmer |
| **K** | Twinkle |
| **I** | Intensity |
| **U** | Ramp Up |
| **D** | Ramp Down |
| **A** | Ramp Up/Down |
| **F** | Fill |
| **H** | Cascade |
| **G** | Foreground |
| **B** | Background |
| Arrow keys | Move to another cell. With **Shift** they make the selection larger |

## Actions without a Key

These actions have no key by default. You can give them one in **File > Key bindings**.

* **Timing:** divide timing marks by 2, 3, 4, 6, 8, 12 or 16, select one of the first nine timing tracks or none, and turn effects into timing marks
* **Playback:** play, stop, play in a loop, all playback speeds, a bit faster or slower, go to the next or previous tag, and play from there
* **Rendering:** Render All, switch background rendering on or off, and switch off rendering for a model or an effect
* **Effects:** align the start, end or both, change the colors only, paste by cell or by time, and edit the description
* **Files and windows:** save the sequence, Save As, Sequence Settings, Import Effects, FPP Connect, the Video Preview, switch the output to the lights on or off, and the first five Jukebox buttons
* **Layout:** align, distribute and flip models, wiring view, node layout, export a drawing, save the layout, and open the submodels, faces, states or model data
