# Show Directory

## **Show** Directory

The xLights Show Directory, also called the show folder, is where all the required xLights sequences, pictures, and user configuration files used to run the sequences are kept. When a sequence (.xsq) is saved and a binary file (.fseq) rendered, both files are created in the show directory. This is the same location where xLights configuration files can be found and the default location where the program will first prompt for, or look for files pertaining to several functions of xLights.

You can keep the .fseq files in another folder: set **FSEQ Directory** in the [Sequences preferences](../chapter-five-menus/file/settings/sequences.md).

To choose or change the show directory:

{% tabs %}
{% tab title="Windows" %}

On the **Layout** tab, click the name of the show folder in the bar below the layout preview, or the folder button to the left of it. The **Show Folder** window opens. It is described below.

**Shift**+click the name to open the folder in File Explorer.

**File > Select Show Folder** (**F9**) skips this window. It lets you pick a folder at once and changes the show folder permanently.
{% endtab %}

{% tab title="Mac" %}

On the **Layout** tab, click the name of the show folder in the bar below the layout preview, or the folder button to the left of it. The **Show Folder** window opens. It is described below.

**Shift**+click the name to open the folder in the Finder.

**File > Select Show Folder** (**F9**) skips this window. It lets you pick a folder at once and changes the show folder permanently.

macOS only lets xLights use folders that you have picked yourself. Picking the show folder in the folder window gives xLights that permission.
{% endtab %}

{% tab title="iPad" %}

On the sequence list, tap the folder with a gear to open the **Settings**. The **Show Folder** section has **Choose Show Folder…**, or **Change Show Folder…** when one is set. See [Show Folder and Settings](../chapter-seven-ipad/show-folder-and-settings.md).
{% endtab %}

{% tab title="Linux" %}

On the **Layout** tab, click the name of the show folder in the bar below the layout preview, or the folder button to the left of it. The **Show Folder** window opens. It is described below.

**Shift**+click the name to open the folder in your file manager.

**File > Select Show Folder** (**F9**) skips this window. It lets you pick a folder at once and changes the show folder permanently.
{% endtab %}
{% endtabs %}

If xLights starts without a show folder, it offers to create one called "xLights" in your Documents folder. Click **No** to pick a folder yourself. On a Mac, always do that: the offered folder is in a hidden Documents folder that belongs to xLights, not in the one you see in the Finder.

xLights checks the folder that you pick. It warns you if the folder is inside a backup, or if it has files in it but no xLights show. On Windows, it refuses a folder inside Program Files.

{% hint style="success" %}
It is useful to have separate show directories for each major event i.e. one for Halloween, one for Christmas or one for the next year. Start a new year directory by copying sequences from the Show Directory of the previous year.
{% endhint %}

{% hint style="success" %}
Keep the folder name, containing the 'xlights\_rgbeffects.xml' file the same when creating a new show folder. Create the new folders in the lower level directory and xLights will automatically adjust file paths. As an example, use "2018/Christmas" then "2019/Christmas" (the last sub folder is the same) instead of "Christmas/2018" and "Christmas/2019".
{% endhint %}

{% hint style="warning" %}
Keep your pictures, videos, faces and music inside the show folder. xLights stores the location of these files relative to the show folder, so they are still found when you move or copy the folder. A file that is somewhere else is stored with its full path, and may not be found on another computer.
{% endhint %}

If you have a show folder c:\show and you move it to e:\xxx\yyy\show it will seamlessly work as long as all the files your sequence needs are in the show folder or one of its subdirectories. Anything located elsewhere will not be moved, but if it is still there it will be used. This is useful if you are moving your setup to a USB drive or Dropbox.

If you keep media in other folders, add them to **Media/Resource Directories** in the [Sequences preferences](../chapter-five-menus/file/settings/sequences.md). xLights also looks for missing files there.

### Change Permanently

![The Current Show Folder part of the Show Folder window](<../../.gitbook/assets/controllers-show-folder-dialog.png>)

**Choose Folder...** sets the location of your primary show directory. This show directory location will be remembered when xLights is closed and reopened.

**Show in Explorer** (**Show in Finder** on a Mac, **Show in File Manager** on Linux) opens the folder. A double-click on the path does the same.

### Change Temporarily

**Choose for This Session...** switches to another show directory for now. The name of the show folder below the layout preview turns orange to show that a temporary show directory is being used. When xLights is closed and reopened, the temporary show directory is forgotten and xLights uses the permanent one again. **Back to Permanent Folder** also switches back. It is only there while a temporary folder is in use. A temporary show directory is handy when importing a sequence.

![The Show Folder window while a folder is used for this session only, with the button Back to Permanent Folder](<../../.gitbook/assets/controllers-show-folder-session.png>)

![The name of the show folder in orange below the layout preview](<../../.gitbook/assets/controllers-show-folder-session-text.png>)

{% hint style="info" %}
**iPad:** In the **Settings**, tap **Switch Temporarily…**. Your normal show folder comes back at the next start.
{% endhint %}

{% hint style="info" %}
When xLights runs in read-only mode, the show folder cannot be changed.
{% endhint %}

### Favorite Show Folders

Use this part of the **Show Folder** window if you often switch between shows. It can hold up to 30 folders.

| Button | Description |
| --- | --- |
| **Switch to Folder** | Uses the selected folder from now on. A double-click on the folder does the same. |
| **Switch for This Session** | Uses the selected folder until xLights closes. |
| **Add Current** | Adds the show folder that is open now. |
| **Rename...** | Changes the name in the list. The folder itself is not renamed. |
| **Remove** | Takes the folder out of the list. The folder itself is not deleted. |

You can also switch in the menu **File > Favorite Show Folders**. **File > Recent Show Folders** has the folders you used last, and **Tools > Search for Show Folders** looks for show folders on your computer.

{% hint style="info" %}
**iPad:** There are no favorites. The **Settings** list the folders you used before under **Recent Show Folders**. Tap one, then tap **Done**.
{% endhint %}

### Base Show Folder

A base show folder is a second folder with controllers and models that several shows share. For example, your Halloween and Christmas shows can both use the same house outline. Change it in the base show folder, and each show can take over the change.

This part of the **Show Folder** window is hidden until you turn on **Enable Base Show Folder Settings** in the [View preferences](../chapter-five-menus/file/settings/view.md).

| Option | Description |
| --- | --- |
| **Choose Folder...** | Sets the base show folder. |
| **Switch for This Session** | Opens the base show folder itself as your show folder until xLights closes, for example to change something in it. |
| **Clear** | Stops using a base show folder. |
| **Update from the base show folder each time the show folder opens** | Takes over changes by itself when you open the show. |
| **Update Now** | Takes over the changes from the base show folder now. |

Controllers and models that come from the base show folder are linked to it, and you can't change their settings here. Right-click one of them for these commands. For models and groups the menu says **Unlink Models from Base Show Folder** or **Unlink Group from Base Show Folder**, and the same for **Promote**.

* **Unlink from Base Show Folder** makes it a normal part of this show, so that you can change it here. It is no longer updated.
* **Promote to Base Show Folder** does the opposite. It copies something from this show to the base show folder, with everything it needs, and links it.

{% hint style="info" %}
**iPad:** In the **Settings**, tap **Base Show Folder**. It has **Choose Base Show Folder…**, **Clear Base Show Folder**, **Auto Update On Open** and **Update From Base Now**. In the layout editor, touch and hold a controller, model or group for **Unlink from Base Show Folder** and **Promote to Base Show Folder**.
{% endhint %}
