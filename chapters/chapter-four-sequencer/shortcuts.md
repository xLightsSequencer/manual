# Shortcuts

## Shortcuts

There are a number of shortcut keys that can be used for functionality or adding effects on the grid. This page explains how to change them and lists the ones you use most in the sequencer. The complete list is in [Keyboard Shortcuts](../../appendicies/keyboard-shortcuts.md).

The sequencer keys work when the grid has the focus, not while you type in a text field. Press **F12** to go back to the grid.

### Changing the Shortcuts

Choose **File > Key bindings** to open the **Edit Key Bindings** window. It lists every action with its shortcut and the place where it works. You can change the keys while xLights is running, and you do not have to edit a file.

1. Type in the search box to find an action or a key, or use the **Show** list to see only the shortcuts of one tab. Click a column heading to sort the list.
2. Select the action.
3. At **Shortcut**, tick the keys to hold down and choose the key from the list.
4. Click **Save**.

If two actions have the same shortcut, both are shown in red with "(duplicate)" and only one of them can work.

| Button | What it does |
| --- | --- |
| **Add Effect** | Makes a shortcut that adds an effect. Choose the **Effect** and, if you like, its **Settings**. |
| **Add Preset** | Makes a shortcut that adds one of your [effect presets](effect-presets.md). |
| **Add Effect Setting** | Makes a shortcut that changes settings of the selected effects, for example `T_TEXTCTRL_Fadein=1.00,T_TEXTCTRL_Fadeout=1.00`. |
| **Clear Shortcut** | Takes the key away from a built-in action. |
| **Remove** | Deletes a shortcut that you added. |

The **Works In** column shows where a shortcut works: on any tab, only on the Sequencer tab or only on the Layout tab. The same key can do one thing on the Layout tab and another on the Sequencer tab.

{% tabs %}
{% tab title="Windows" %}
The keys to hold down are **Ctrl**, **Alt** and **Shift**.
{% endtab %}

{% tab title="Mac" %}
The keys to hold down are **Control ⌃**, **Option ⌥**, **Shift ⇧** and **Command ⌘**. A shortcut with Ctrl on Windows is a shortcut with Command on a Mac, and Alt is Option.
{% endtab %}

{% tab title="iPad" %}
The shortcuts cannot be changed. **Help > Key Bindings…** shows the list.
{% endtab %}

{% tab title="Linux" %}
The keys to hold down are **Ctrl**, **Alt** and **Shift**.
{% endtab %}
{% endtabs %}

The shortcuts are stored in the file xlights\_keybindings.xml. [**File > Preferences > Other > Use Key Bindings From**](../chapter-five-menus/file/settings/other.md) sets whether each show folder has its own shortcuts (**Show Folder**) or all your show folders use the same ones (**AppData-shared**).

**Help > Key Bindings** shows the list without letting you change anything.

### Common Sequencer Shortcuts

| Windows and Linux | Mac | Function |
| --- | --- | --- |
| **Space** | **Space** | Plays or stops |
| **t** | **t** | Adds a timing mark at the play position |
| **s** | **s** | Splits the timing mark at the play position |
| **+** | **+** | Zooms in. Also available with **Ctrl** (**Cmd** on a Mac) and the mouse wheel |
| **-** | **-** | Zooms out. Also available with **Ctrl** (**Cmd** on a Mac) and the mouse wheel |
| **Shift+R** | **Shift+R** | Generates random effects |
| **F5** | **F5** | Applies the current effect settings to all selected effects |
| **Shift+U** | **Shift+U** | Sets a fade in of one second on the selected effects |
| **Shift+D** | **Shift+D** | Sets a fade out of one second on the selected effects |
| **Ctrl+Shift+K** | **Cmd+Shift+K** | Opens the Command Palette |

These keys add an effect to the selected cells of the grid. They do nothing while an effect is selected. They are the same on Windows, Mac and Linux.

| Key | Effect |
| --- | --- |
| **o** | On |
| **Shift+O** | Off |
| **u** | On - Ramp Up |
| **d** | On - Ramp Down |
| **m** | Morph |
| **c** | Curtain |
| **i** | Circles |
| **b** | Bars |
| **y** | Butterfly |
| **f** | Fire |
| **Shift+F** | Fan |
| **g** | Garlands |
| **p** | Pinwheel |
| **r** | Ripple |
| **x** | Text |
| **Shift+S** | Spirals |
| **w** | Color Wash |
| **n** | Snowflakes |

{% hint style="success" %}
A shortcut for an effect can also set the options of the effect. The On - Ramp Up shortcut, for example, is the On effect with the start intensity set to 0% and the end intensity set to 100%.
{% endhint %}

### Shortcuts on the iPad

With a keyboard connected, the iPad app has its own set of shortcuts. These are the ones you use most:

| iPad | Function |
| --- | --- |
| **Space** | Plays or pauses |
| **T** | Adds a timing mark at the play marker |
| **S** | Splits the timing mark at the play marker |
| **⌘Z**, **⇧⌘Z** | Undo and redo |
| **⌘D** | Duplicates the selected effects |
| **⇧⌘K** | Opens the Command Palette |

There are no keys that add an effect on the iPad. All iPad shortcuts are in [Keyboard Shortcuts](../../appendicies/keyboard-shortcuts.md).

### Command Palette

Press **Ctrl+Shift+K** (**Cmd+Shift+K** on a Mac) to open the [Command Palette](command-palette.md), a searchable launcher for any menu command or effect. Start typing and the list filters with a fuzzy match; use the keyboard to navigate and run the chosen command or drop the chosen effect. On the iPad, press **⇧⌘K** or choose **Edit > Command Palette…**.

### Radial Effect Wheel

Double-clicking an empty area of the sequencer grid pops up a radial wheel of your key-bound effects centered on the cursor, so you can drop an effect without going to the effects toolbar. The effect fills the timing mark you clicked in, or one second if there is no timing mark. To change which effects are on the wheel, add or remove effect shortcuts in **File > Key bindings**. (It is not shown on timing tracks, and not on the iPad.)

### Dividing Timings

Keyboard shortcuts are available to divide the selected timing marks by 2, 3, 4, 6, 8, 12 or 16, making it quick to build up subdivided timing tracks. They have no key until you choose one in **File > Key bindings**.
