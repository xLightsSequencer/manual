# Preferences

The Preferences window groups all of the global xLights settings into a number of pages.

{% tabs %}
{% tab title="Windows" %}

Open **File > Preferences...** or press **Ctrl+,**.

The pages are listed down the left side of the dialog with an icon for each. Click a page to display its settings, and scroll if the page is taller than the dialog. Click **OK** to save the changes on all pages, or **Cancel** to drop them.

{% endtab %}

{% tab title="Mac" %}

Open **Preferences...** from the **xLights** menu, next to the Apple menu, or press **Cmd+,**.

The pages are icons in a toolbar across the top of the window. Each change applies as soon as you make it. There is no **OK** or **Cancel** button. Close the window when you are done.

{% endtab %}

{% tab title="iPad" %}

On the sequence list, tap the **Settings** button (a folder with a gear) in the toolbar. Tap **Done** to save.

The iPad has fewer settings, and some are in other places:

| Desktop page | On the iPad |
| --- | --- |
| Backup | **Settings > Backup** |
| View | **Settings > General** has **Hide Preset Previews**. **View > Zoom To Play Marker** sets how the timeline zooms. The Layout Editor has a **Handles** button for the handle size. |
| Effects Grid | The menu above the row names in the sequencer. It shows the name of the current view. The bell is in **Settings > Rendering**. |
| Sequences | **Settings > Saving and FSEQ Files**, **Rendering** and **Media Folders** |
| Check Sequence | The **Disable Checks** section of **Tools > Check Sequence...** |
| Services | **Tools > AI Services...** |
| Output | The automation settings are in **Settings > Automation** |
| Other | Some are in **Settings > General** and **Collaboration**. See [Other](other.md). |
| Random Effects, Colors, Toolbars | Not on the iPad |

{% endtab %}

{% tab title="Linux" %}

The same as on Windows: **File > Preferences...** or **Ctrl+,**, with the list of pages on the left and **OK** and **Cancel** at the bottom.

{% endtab %}
{% endtabs %}

![The Preferences dialog on Windows, with the list of pages on the left](<../../../../.gitbook/assets/prefs-window.png>)

A few settings show on one system only. Their pages say so.

## Backup

Backup Preferences contains all the backup and restore settings.

{% content-ref url="backup.md" %}
[backup.md](backup.md)
{% endcontent-ref %}

![The Backup page of Preferences](<../../../../.gitbook/assets/prefs-backup.png>)

## View

View Preferences contains settings related to the scaling and size of items on the screen, the House Preview and moving around the 3D layout.

{% content-ref url="view.md" %}
[view.md](view.md)
{% endcontent-ref %}

![The View page of Preferences](<../../../../.gitbook/assets/prefs-view.png>)

## Effects Grid

Effects Grid Preferences contains settings for the Sequencer Effects Grid.

{% content-ref url="effects-grid.md" %}
[effects-grid.md](effects-grid.md)
{% endcontent-ref %}

![The Effects Grid page of Preferences](<../../../../.gitbook/assets/prefs-effects-grid.png>)

## Sequences

Sequences Preferences contains settings for rendering and saving sequences.

{% content-ref url="sequences.md" %}
[sequences.md](sequences.md)
{% endcontent-ref %}

![The Sequences page of Preferences](<../../../../.gitbook/assets/prefs-sequences.png>)

## Output

Output Preferences are related to sending data to physical hardware.

{% content-ref url="output.md" %}
[output.md](output.md)
{% endcontent-ref %}

![The Output page of Preferences](<../../../../.gitbook/assets/prefs-output.png>)

## Check Sequence

Turns off some of the checks made by [Check Sequence](../../tools/README.md#check-sequence). All the boxes are clear by default, so every check runs. Tick a box to stop that check.

![The Check Sequence page of Preferences](<../../../../.gitbook/assets/prefs-check-sequence.png>)

| Option | Description |
| --- | --- |
| **Controllers** | |
| Disable checks on duplicate use of universe/id across controllers. | You can tick this if you use unicast and do not use #universe:startchannel addressing. |
| Disable checks for non-contiguous channels on controller ports. | Safe to tick if all your controllers support virtual strings. |
| **Models and Groups** | |
| Disable checks for groups containing models from different previews. | Groups that mix previews can make models appear in other views with no obvious reason. |
| Disable checks for duplicate nodes in model groups. | Duplicate nodes in a group can make pixels light at unexpected times. |
| Disable custom model size checking. | Large custom models with mostly empty cells make rendering slower. |
| **Effects and Media** | |
| Disable transition time checking. | Transitions that overlap, or are longer than the effect, can dim the effect more than you expect. |
| Disable sketch image file checking. | The image file of a Sketch effect is not needed for rendering. |
| Disable media compatibility checking. | Checks that video and audio files are in formats that will keep working in later versions of xLights and on the iPad. |

{% hint style="warning" %}
Turning checks off makes the report shorter, but it can also hide the cause of wrong pixels lighting up or slow rendering. Make sure you understand a check before you turn it off.
{% endhint %}

## Random Effects

The Random Effects page sets which effects are used by the **Create Random Effects** right-click menu option in the sequencer. Under **Effects Used by Generate Random**, tick each effect that xLights may choose. Effects that need a file or other setup to show anything useful, such as Pictures, Shader, State and Text, are not ticked at first.

![The Random Effects page of Preferences, with a check box for each effect](<../../../../.gitbook/assets/prefs-random-effects.png>)

![Create Random Effects in the right-click menu of the effects grid](<../../../../.gitbook/assets/sequencer-create-random-effects-menu.png>)

{% hint style="info" %}
**iPad:** The iPad has **Create Random Effects**, but no list to choose the effects from.
{% endhint %}

## Colors

The Colors page allows the user to change the colors that xLights uses in the sequencer, on the Layout tab and in the import window.

{% content-ref url="color-manager.md" %}
[color-manager.md](color-manager.md)
{% endcontent-ref %}

![The Colors page of Preferences](<../../../../.gitbook/assets/prefs-colors.png>)

## Other

Other Preferences contains settings that did not fall under the other categories.

{% content-ref url="other.md" %}
[other.md](other.md)
{% endcontent-ref %}

![The Other page of Preferences](<../../../../.gitbook/assets/prefs-other.png>)

## Toolbars

The Toolbars page sets which effects appear on the Effects toolbar, and their order.

{% content-ref url="toolbars.md" %}
[toolbars.md](toolbars.md)
{% endcontent-ref %}

## Services

The Services page lets you enable and configure third-party AI services. Once enabled, these services can be used inside xLights to generate color palettes, generate images (for example for the Pictures effect), find the words of a song for a timing track, and assist with automatically mapping imported sequences.

{% content-ref url="services.md" %}
[services.md](services.md)
{% endcontent-ref %}

![The Services page of Preferences](<../../../../.gitbook/assets/prefs-services.png>)
