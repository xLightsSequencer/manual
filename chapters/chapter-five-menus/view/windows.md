# Windows

## Windows

There are a number of windows that enable simultaneous display of different views in xLights. When xLights first loads, a default set of windows is displayed. To open or close a window, select **View > Windows** and click the window. Open windows have a check mark. You can also use the buttons of the Windows toolbar.

Each window can be moved and docked to another place in the main window, or moved to another monitor. See [Windows](../../chapter-four-sequencer/windows.md) in the Sequencer chapter for moving and docking.

![View menu with the Windows submenu open](<../../../.gitbook/assets/sequencer-view-windows-menu.png>)

![Windows toolbar](<../../../.gitbook/assets/sequencer-windows-toolbar.png>)

Each window has a shortcut. On a Mac, use **Cmd** in place of **Ctrl** and **Option** in place of **Alt**. You can change these keys, see [Shortcuts](../../chapter-four-sequencer/shortcuts.md).

| Window | Shortcut | Window | Shortcut |
| --- | --- | --- | --- |
| Effect Settings | **Ctrl+F1** | Effect Dropper | **Ctrl+F9** |
| Colors | **Ctrl+F2** | Effect Presets | **Ctrl+F10** |
| Layer Settings | **Ctrl+F3** | Search Effects | **Ctrl+F11** |
| Layer Blending | **Ctrl+F4** | Perspectives | **Ctrl+F12** |
| Model Preview | **Ctrl+F5** | Value Curves | **Alt+F12** |
| House Preview | **Ctrl+F6** | Color Dropper | **Alt+F11** |
| Display Elements | **Ctrl+F7** | Jukebox | **Ctrl+Alt+F8** |
| Effect Assist | **Ctrl+F8** | | |

{% hint style="info" %}
**iPad:** The iPad shows the previews and an inspector with the effect settings instead of these windows. See [Windows on the iPad](#windows-on-the-ipad).
{% endhint %}

### ![Display Elements icon](<../../../.gitbook/assets/view-icon-display-elements.png>) Display Elements

The Display Elements window sets which models, groups and timing tracks are in the sequence and in each view, and in what order. It is described in the Views, Timing Tracks and Models pages of the Sequencer chapter.

![Display Elements window with the available models on the left and the views and added models on the right](<../../../.gitbook/assets/sequencer-display-elements.png>)

{% content-ref url="../../chapter-four-sequencer/views.md" %}
[views.md](../../chapter-four-sequencer/views.md)
{% endcontent-ref %}

### ![Model Preview icon](<../../../.gitbook/assets/view-icon-model-preview.png>) Model Preview

The Model Preview window displays the effects on a model as the sequence is playing. With the window open, click a model name on the left of the sequencer grid to show that model. Right-click the name and select **Play** to play the sequence for that model.

![Model Preview window with an effect playing on a tree](<../../../.gitbook/assets/view-model-preview.png>)

### ![House Preview icon](<../../../.gitbook/assets/view-icon-house-preview.png>) House Preview

The House Preview window displays the effects of your entire display. If your show has more than one preview, right-click the window to choose which one it shows, or open the others in windows of their own with **View > Previews**. See [Layout Preview](../../chapter-four-tabs/layout-preview.md).

When the House Preview is in its own window, right-click it and select **Keep on Top** to keep it above other programs.

![House Preview window with the whole display](<../../../.gitbook/assets/view-house-preview.png>)

### ![Effect Settings icon](<../../../.gitbook/assets/view-icon-effect-settings.png>) Effect Settings

The Effect Settings window displays the current or last effect that is being worked with. If an effect on the grid is selected or a new effect dragged to the grid, then this window gets updated with the ‘current’ effect.

![Effect Settings window with the settings of a Butterfly effect](<../../../.gitbook/assets/view-effect-settings.png>)

Use the window to modify the attributes of the effect as required. The results of the change are displayed in the Model Preview window when the effect is selected, and in the House Preview window when the sequence is played.

The button with the dice picks random settings and colors. The lock next to a setting keeps the dice from changing it.

The small curve buttons next to some settings are described in [Value Curves](../../chapter-four-sequencer/value-curves.md).

{% hint style="success" %}
You can change several effects of the same kind at once. For example, you want 5 Circles effects to have 10 circles each.

* To change only one setting, select the effects by holding down **Ctrl** (**Cmd** on a Mac) when you click them. Then right-click the setting and select **Bulk Edit**.
* To make all settings the same, change them in the window and click **Update** (**F5**). xLights asks first, because this replaces all settings of the selected effects.
{% endhint %}

### ![Colors icon](<../../../.gitbook/assets/view-icon-colors.png>) Colors

The Colors window enables the user to change the colors of the current effect that is being worked with. If an effect on the grid is selected or a new effect dragged to the grid, then this window shows the colors of that effect.

![Colors window with the palette and the color sliders](<../../../.gitbook/assets/sequencer-colors-window.png>)

Use the window to modify the colors of the effect as required. The results of the change are displayed in the Model Preview window when the effect is selected, and in the House Preview window when the sequence is played.

{% hint style="success" %}
You can change the colors of several effects at once. For example, 5 Spirals effects on different models need the same colors. Select the effects by holding down **Ctrl** (**Cmd** on a Mac) when you click them. Change the palette, then open the palette menu and select **Update Only Colors**. The other settings of the effects stay as they are.
{% endhint %}

Click one of the colors to choose or create any color you desire. This opens the color window of your computer, which looks different on Windows, Mac and Linux.

xLights also has a color window of its own, with a color disc, sliders, a list of named colors and the colors you used last. To use it, turn on **Use custom color picker** on the [Other](../file/settings/other.md) page of the preferences.

![Color window of xLights with the color disc, the sliders and the named colors](<../../../.gitbook/assets/view-color-window.png>)

{% content-ref url="../../chapter-four-sequencer/changing-an-effect/changing-color-settings.md" %}
[changing-color-settings.md](../../chapter-four-sequencer/changing-an-effect/changing-color-settings.md)
{% endcontent-ref %}

### ![Layer Blending icon](<../../../.gitbook/assets/view-icon-layer-blending.png>) Layer Blending

The Layer Blending window sets how an effect is mixed with the layers below it, and how it starts and ends.

* **Suppress Effect Until Frame** and **Freeze Effect At Frame** start the effect later, or hold it still from a certain frame.
* **Morph** is used with two or more layers. If selected, effect #1 will morph/blend/fade into effect #2 during the time in which the effects are placed.
* **Layer Method** chooses how the two layers are combined.
* **In Transition** and **Out Transition** fade or wipe the effect in and out.

![Layer Blending window with the layer method and the transitions](<../../../.gitbook/assets/view-layer-blending.png>)

{% content-ref url="../../chapter-four-sequencer/layers/layer-blending.md" %}
[layer-blending.md](../../chapter-four-sequencer/layers/layer-blending.md)
{% endcontent-ref %}

### ![Layer Settings icon](<../../../.gitbook/assets/view-icon-layer-settings.png>) Layer Settings

The Layer Settings window has two tabs. The first tab (Buffer) defines how the effect will be adjusted during the render process in the buffer for the Model or Model Group. The second tab (Roto-Zoom) rotates and zooms the effect.

{% tabs %}
{% tab title="Buffer" %}

![Buffer tab of the Layer Settings window](<../../../.gitbook/assets/view-layer-settings-buffer.png>)

{% endtab %}

{% tab title="Roto-Zoom" %}

![Roto-Zoom tab of the Layer Settings window](<../../../.gitbook/assets/view-layer-settings-roto-zoom.png>)

{% endtab %}
{% endtabs %}

{% content-ref url="../../chapter-four-sequencer/layers/layer-settings.md" %}
[layer-settings.md](../../chapter-four-sequencer/layers/layer-settings.md)
{% endcontent-ref %}

### ![Effect Dropper icon](<../../../.gitbook/assets/view-icon-effect-dropper.png>) Effect Dropper

The Effect Dropper window displays all the effects and enables you to drag one to the sequencer grid.

![Effect Dropper window with an icon for each effect](<../../../.gitbook/assets/view-effect-dropper.png>)

You can do the same with the Effects toolbar:

![Effects toolbar](<../../../.gitbook/assets/view-effects-toolbar.png>)

{% hint style="info" %}
To change the size of the effect icons, use **Effect Icon Size** on the [View](../file/settings/view.md#effect-icon-size) page of the preferences. There are 4 sizes. To hide effects or change their order on the toolbar, see [Toolbars](../file/settings/toolbars.md).
{% endhint %}

### Value Curves

The Value Curves window shows your saved value curves and the ones that come with xLights. Drag a curve onto the curve button of the effect setting you want to use it for. To remove a curve from a setting, drag the blank button before the first curve onto the curve button of the setting.

![Value Curves window with the saved curves](<../../../.gitbook/assets/view-value-curves.png>)

### Color Dropper

The Color Dropper window shows colors and color curves: the ones you saved, the ones that come with xLights, and the ones used in the open sequence. Drag one onto a color in the Colors window.

![Color Dropper window with colors and color curves](<../../../.gitbook/assets/view-color-dropper.png>)

### Effect Assist

The Effect Assist window helps you see how an effect is being drawn. It works with some effects only, such as Morph, Pictures and Sketch. By default it opens when you select one of those, see [Effect Assist Window](../file/settings/view.md#effect-assist-window) in the preferences.

![Effect Assist window with the start and end lines of a Morph effect](<../../../.gitbook/assets/view-effect-assist.png>)

For example, if you open this window for a Morph effect, the window will display a grid corresponding to the x,y coordinates. If you then grab a slider for the morph effect and move it, the Effect Assist window shows exactly where the coordinate is being moved to, making it easier to determine what is being done to the effect.

You can also grab a corner of the image in the Effect Assist window and move it and have the slider values update in real time.

If you want single line morphs instead of area morphs then it's easier to just click with the left mouse button to set the start points and click with the right mouse button to set the end points. For areas you can either click and drag with either button or drag the handles.

### Effect Presets

The Effect Presets window lists your saved effects, in groups. Select a preset to see a preview, and click **Apply Preset** to put it on the selected cell of the grid. You can also add, rename, update, import and export presets here.

{% content-ref url="../../chapter-four-sequencer/effect-presets.md" %}
[effect-presets.md](../../chapter-four-sequencer/effect-presets.md)
{% endcontent-ref %}

### Select Effects

The Select Effects window selects effects by type, model, time and color. You can then change all of them with **Bulk Edit**. This allows you, for example, to select all the Pinwheel effects on your mini trees and change the number of arms at once.

![Select Effects window with the effect type, model, time and color filters and the list of effects](<../../../.gitbook/assets/view-select-effects.png>)

| Option | What it does |
| --- | --- |
| **Effect Type** | The kind of effect to look for. |
| **Render Style** | Only effects with this render style, or **Any**. |
| **Model** | The models that have this effect. Only effects on the highlighted models are listed. |
| **Time** | Only effects between **Start** and **End**. |
| **Color** | Only effects that use this color. The slider sets how close the color must be. **Reset** turns this filter off. |
| **Effects by Time** | The effects that were found. The ones you highlight here are selected on the grid. |
| **Refresh** | Looks again, after you have changed the sequence. |

The **Select All** buttons highlight the whole list or use the whole length of the sequence.

### Search Effects

The Search Effects window finds effects by the text in their settings, such as the name of a picture or the words of a Text effect.

1. Choose a model, or `<<ALL>>` for all of them.
2. Type the text and click **Find**. Tick **Regex** first if the text is a regular expression.
3. Click the effects in the list to select them on the grid, or click **Select All**.

### Video Preview

If the media file of your sequence is a video, the Video Preview window shows the picture while you sequence to its sound.

### Jukebox

The Jukebox window has 50 buttons. Link an effect to a button, and click the button to play that effect live, for example as a DJ or in a theater. xFade can use these links too.

![Jukebox window with 50 numbered buttons, a few of them linked](<../../../.gitbook/assets/view-jukebox.png>)

To link a button:

1. Right-click the button. The **Link Jukebox Button** window opens.
2. Choose **Play one effect** and pick the model, the layer and the start time. Or choose **Play the first effect with a description** and pick a description. You give an effect a description with **Description** in its right-click menu on the grid.
3. Type a **Tooltip** to remember what the button does.
4. Clear **Loop effect playback** if the effect should play only once.
5. Click **OK**. **Remove Link** makes the button free again.

Buttons without a link are red. Click one of those to stop playing. The links are saved in the sequence. You can give the first 5 buttons a key in [**File > Key bindings**](../file/README.md#key-bindings).

### Find Effect Data

This window tells you which effect lights up a node, when you see light that you did not expect.

1. On the grid, open the model until you see the rows of its nodes.
2. Right-click the row of the node, at the time you want to know about, and select **Find Possible Source Effects**.
3. The window lists the effects that could be the cause, with the element, the strand or submodel, the layer or node, the effect and its start time. Double-click a line to go to that effect.

If the list is empty, use **Render All** and try again.

## Suppress Dock

Tick **House Preview** or **Model Preview** in **View > Windows > Suppress Dock** to keep that window from docking in the main window. This is useful when you want it to float close to the edge, or on another monitor.

## Dock All

**View > Windows > Dock All** docks all open windows that float.

## Perspectives

A perspective saves your current window positions, so that you can get them back later.

{% content-ref url="perspective-definition.md" %}
[perspective-definition.md](perspective-definition.md)
{% endcontent-ref %}

<a id="reset-to-default"></a>

## Reset to Defaults

**View > Windows > Reset to Defaults** puts the windows of the Layout and Sequencer tabs, and the extra preview windows, back in their default places at once. The toolbars go back to their default places the next time you start xLights. Use this option if you are missing a window or a toolbar.

## Windows on the iPad

* The previews can stay in the main window, or be detached to a window of their own with the **View** menu.
* The inspector has the **Effect**, **Colors**, **Blending** and **Buffer** settings, in place of the Effect Settings, Colors, Layer Blending and Layer Settings windows. The **View** menu can open each of them in a new window.
* **Edit Display Elements…** and **Jukebox…** are in the **View** menu. Touch and hold a jukebox button to link it.
* For effect presets, select **Edit > Effect Presets…**, or touch and hold an effect and select **Manage Presets…**.
* **Find Effect Data** is in the **Tools** menu. It searches by effect type, by text in the settings and by model name. Touch and hold a node row and select **Find Possible Source Effects** to find what lights up a node.
* There are no Select Effects and Search Effects windows, and no Suppress Dock.
