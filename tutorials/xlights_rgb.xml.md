# Editing xlights\_rgbeffects.xml

## Editing the xlights\_rgbeffects.xml File

{% hint style="warning" %}
This is **very dangerous**. Proceed at your own risk. A mistake in this file can cost you your whole layout.
{% endhint %}

Most of your layout is stored in the file `xlights_rgbeffects.xml` in your show folder. Occasionally a part of the file may get damaged, and someone who helps you may ask you to edit it. This section describes what is in the file and how to edit it safely.

### Try This First

You often do not need to edit the file at all. **File > Restore Backup** puts back an older version of it. See [Restore Backup](../chapters/chapter-five-menus/file/backup-and-recovery.md#restore-backup).

If you still need to edit the file:

1. Press **F10** in xLights, or choose **File > Backup**. This backs up this file and the other files of your show.
2. Close xLights on every computer and iPad that uses the show folder. If xLights is open, it can write over your changes.
3. Edit the file as described below.

{% hint style="info" %}
**iPad:** The iPad app cannot edit this file as text. Restore a backup in the app, or edit the file on a computer. See [Back Up and Restore](../chapters/chapter-seven-ipad/show-folder-and-settings.md#back-up-and-restore).
{% endhint %}

### Choose an Editor

{% tabs %}
{% tab title="Windows" %}

Notepad++ is a good free editor for this. It is described below.
{% endtab %}

{% tab title="Mac" %}

Notepad++ is not made for the Mac. Use a text or code editor that can show XML and fold its sections. Do not use a word processor. If you use TextEdit, turn off smart quotes, because they break the file.
{% endtab %}

{% tab title="Linux" %}

Notepad++ is not made for Linux. Use a text or code editor that can show XML and fold its sections.
{% endtab %}
{% endtabs %}

### Using Notepad++

Download and install the latest version of Notepad++ if you do not have it. The pictures show an older version, so your screen and options may be slightly different. Once installed, open the **Plugins** menu and install the **XML Tools** plugin.

![The Plugin Manager of Notepad++ with XML Tools ticked](<../.gitbook/assets/xml-notepad-plugin-manager.jpg>)

### The xlights\_rgbeffects.xml File

Go to your show folder (or the folder with the file that must be edited) and open `xlights_rgbeffects.xml`.

![The Open window of Notepad++ with xlights_rgbeffects selected in the show folder](<../.gitbook/assets/xml-open-rgbeffects.jpg>)

When the sections are closed, the file looks similar to this:

![The file with all its sections closed](<../.gitbook/assets/xml-sections-collapsed.png>)

These are the main sections. Your file may not have all of them, and the order can differ.

| Section | What is in it |
| --- | --- |
| `models` | Your models |
| `modelGroups` | Your model groups |
| `view_objects` | The 3D objects, such as the house and the ground |
| `layoutGroups` | Extra previews |
| `views` | Views for the sequencer |
| `effects` | Effect presets, in older shows |
| `perspectives` | Perspectives (saved window layouts) |
| `palettes` | Color palettes, in older shows |
| `modelSets` | Model sets, which are models that move together |
| `colors` | Your own xLights colors |
| `settings` | Settings of the show, such as the background picture |
| `Viewpoints` | Saved camera positions |

Some things are in other files in the show folder:

| File | What is in it |
| --- | --- |
| `xlights_networks.xml` | Your controllers |
| `xlights_effectpresets.json` | Effect presets |
| `xlights_keybindings.xml` | Keyboard shortcuts |

Click the **+** sign to open a section. In the following picture, the `views` section is open.

![The file with the views section open](<../.gitbook/assets/xml-views-expanded.jpg>)

In the following picture, the `settings` section is open too.

![The file with the settings section open](<../.gitbook/assets/xml-settings-expanded.jpg>)

In the following picture, the `models` section is open.

![The file with the models section open, one line for each model](<../.gitbook/assets/xml-models-expanded.jpg>)

In the following picture, the `modelGroups` section is open.

![The file with the modelGroups section open, one line for each group](<../.gitbook/assets/xml-model-groups-expanded.jpg>)

Each section starts and ends with a tag. The two tags belong together, such as `<views>` and `</views>`. When you click one of them, Notepad++ highlights the other. It can be on the same line or many lines further down.

![The start tag and the end tag of modelGroups, both highlighted](<../.gitbook/assets/xml-matching-tags.jpg>)

In the version in the pictures, **Ctrl+Alt+Shift+B** indents the file and **Ctrl+Alt+Shift+A** puts each attribute on its own line. If the keys do not work in yours, look in **Plugins > XML Tools**.

{% hint style="info" %}
If you have been asked to delete a section, select everything from the start tag up to and including the end tag, and press **Delete**. If you delete only one of the two tags, the file is broken.
{% endhint %}

When you are done, choose **Plugins > XML Tools > Validate now**. In newer versions the name can be slightly different. It tells you if the file is still well formed.

![The XML Tools menu with Validate now marked](<../.gitbook/assets/xml-validate-now.jpg>)

Save the file. Then open xLights and check your models on the **Layout** tab before you save anything. If something is wrong, use **File > Restore Backup** to go back to the backup you made.
