# Effect Presets

## Effect Presets

Presets are a way to save an effect and easily recall it later to speed up sequencing. A preset can hold one effect, or many effects on several layers and models. Presets are saved with your show, so you can use them in all its sequences.

To open the window, select **View > Windows > Effect Presets** or press **Ctrl+F10** (**Cmd+F10** on a Mac). You can also right-click the sequencer grid and select **Effect Presets**.

![Effect Presets window with groups, a selected preset and its preview](<../../.gitbook/assets/sequencer-effect-presets.png>)

You can also send snippets of your effects to other people, and import and use snippets supplied by other people, without having to import an entire model.

The Effect Presets window enables presets to be managed. You can put them in groups and perform a number of actions. A preview shows what the selected preset looks like. To find a preset by name, type a part of it in the search box and click **Search**.

Each preset name is followed by the number of effect layers it uses and its length.

![Number of layers and length behind the preset names](<../../.gitbook/assets/sequencer-effect-presets-labels.png>)

| Example           | Meaning                                                                                       |
| ----------------- | --------------------------------------------------------------------------------------------- |
| \[3, 1500ms]      | Three layers, 1500 milliseconds (1.5 seconds) long.                                           |
| \[3R, 1500ms]     | The **R** means that it was saved as **Relative**. See [Smart Presets](#smart-presets).       |
| \[2+3, 1500ms]    | Two empty layers, and then three layers with effects.                                         |

{% hint style="info" %}
**iPad:** Select **Edit > Effect Presets…**, press **Cmd+Shift+P**, or touch and hold an effect and select **Manage Presets…**. See [Presets on the iPad](#presets-on-the-ipad).
{% endhint %}

### New Preset

To save effects as a preset:

1. Select the effects that you want to save on the grid. They can span layers and models.
2. Open the Effect Presets window.
3. Select the group for the preset. To make a new one, click **Add Group** and give it a name that describes the type of effect ('Spirals').
4. Look at **Apply preset as:**. The new preset is saved with the choice that is selected there, **Relative** or **Using Layers**. See [Smart Presets](#smart-presets).
5. Click **New Preset**, give the preset a name ('Red and White Spirals') and click **OK**.

Each name can be used only once in a group.

{% hint style="info" %}
You can't change **Relative** or **Using Layers** while a group is selected. To change it, first select any preset in that group. Then make your choice and click **New Preset**. The new preset goes into the same group.
{% endhint %}

### Retrieve Preset / Apply Preset

To use a preset that has been saved, click the place on the grid where you want it to start. Then double-click the preset in the Effect Presets window, or select it and click **Apply Preset**.

If you use a preset often, you can give it its own key in **File > Key bindings**. Click **Add Preset** there.

{% hint style="info" %}
Presets that were made in AC mode have **AC** in their label. They can only be applied in AC mode, and other presets can't.
{% endhint %}

### Updating a Preset

To change what a preset holds, select the new effects on the grid, select the preset and click **Update Preset**. xLights asks before it replaces the preset. Effects that you placed with the preset before do not change. If you want them to change too, use an [effect symbol](effect-symbols.md).

### Export Preset

To export a preset, select it in the Effect Presets window and click **Export**. Specify a name and click **Save**. This makes a file with the selected name and the extension .xpreset.

If you select a group, the whole group is exported. Select **Effect Presets** at the top of the list to export all your presets.

![Windows save window with the name of the preset file](<../../.gitbook/assets/sequencer-effect-preset-export.png>)

### Import Presets

To import presets, select the group you want them in and click **Import**. Browse to the .xpreset file, select it and click **Open**. You can select more than one file. The presets keep the names they were saved with. If the group already has a preset or group with the same name, that one is not imported and xLights tells you so.

To use the presets of another show, open that show, export its presets and import the file in your own show. If that show was last saved with a version before 2026.04, you can also select its xlights\_rgbeffects.xml file here instead of an .xpreset file. Newer versions save presets in a separate file.

### Maintaining Presets

* **Move:** Drag a preset or a group to another group to move it.
* **Change the order:** The **^^**, **^**, **v** and **vv** buttons move a preset to the top, up, down and to the bottom of its group. Right-click the list and select **Sort Group** or **Sort All** to put names in alphabetical order.
* **Rename or delete:** Select the preset or group and click **Rename** or **Delete**. xLights asks before it deletes. If you delete a group, everything in it is deleted too.

Your presets are saved in the show folder when you save the layout. To save them, go to the **Layout** tab and save it. If there are changes that are not saved when you close xLights, it asks whether to save them.

If you don't need the previews, tick **Hide Preset Previews** on the **View** page of the preferences.

### Docking the Presets Window

The Effect Presets window opens as a loose window. You can dock it into the main xLights window like the other panels: drag it by its title to an edge of the sequencer. It then stays open next to the grid.

### Smart Presets

The choice under **Apply preset as:** tells xLights what to do with the layers in a preset:

| Choice           | What it does                                                                                                                                                    |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Relative**     | Puts the first effect on the row you clicked and the others on the rows below it, whatever those rows are. The layers the effects came from do not matter.      |
| **Using Layers** | Puts each effect on the same layer number as it was saved from, on the model you clicked. Layers that are missing are added. Use this for effects with layers. |

When you select a preset, xLights selects the choice it was saved with. You can change it before you apply the preset.

{% hint style="info" %}
Copy and paste on the grid (**Ctrl+C** and **Ctrl+V**, **Cmd+C** and **Cmd+V** on a Mac) has its own setting for this. It is **Paste As** on the [Effects Grid](../chapter-five-menus/file/settings/effects-grid.md) page of the preferences.
{% endhint %}

### Base Show Folder Presets

If you use a base show folder, its presets are under **From Base** at the top of the list. You can apply them in your sequences like your own, so all shows that build on the base folder can share them. If you change them, xLights asks whether to save the changes to the base show folder. You can't import presets into this part of the list.

### Presets on the iPad

Select **Edit > Effect Presets…**, or touch and hold an effect and select **Manage Presets…**.

* **Save:** Select effects on the grid, open the window and tap **Save Selection as Preset**. To save one effect, you can also touch and hold it and select **Save as Preset…**.
* **Apply:** Select an effect on the grid, select a preset and tap **Apply**. The preset takes the place of the selected effect. If you selected several effects, the preset takes the place of each of them. **Apply Mode** has the same **Relative** and **Using Layers** choices as the desktop. **Auto** uses the one that fits the preset.
* **Groups:** Tap **New Group** to add one. Touch and hold a preset or group to rename, move or delete it.
* **Update:** Touch and hold a preset and select **Update from Selected Effect**. This works with one effect.
* **Share:** **Import…** reads .xpreset files. **Export as .xpreset…** writes all your presets to one file.

The iPad shows a still picture of each preset. Presets under **From Base** can be applied, but not changed.
