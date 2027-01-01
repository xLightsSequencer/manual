# File

## File

The File menu enables you to create a new xLights sequence, open an existing xLights sequence, Save, Save As or Close a sequence that is currently open, select a show folder, back up and restore your show folder, change the preferences and quit the xLights application. Many of these actions can also be done using shortcut keys and via the icons at the left end of the toolbar.

![Toolbar icons for Open Show Directory, New Sequence, Open Sequence, Save, Save As and Render All](<../../../.gitbook/assets/file-menu-toolbar.png>)

![The File menu](<../../../.gitbook/assets/file-menu.png>)

{% tabs %}
{% tab title="Windows" %}
**Preferences...** and **Quit** are in the File menu, as in the picture.
{% endtab %}

{% tab title="Mac" %}
* **Preferences** (**Cmd+,**) and **Quit** (**Cmd+Q**) are in the **xLights** menu.
* The File menu also has **Revert To...** and **Open New xLights Instance**. See [Mac only](#mac-only).
{% endtab %}

{% tab title="iPad" %}
The **File** menu has **Close**, **Save**, **Save As…**, **Revert to Last Saved…**, **Back Up Show Folder…**, **Restore Backup…** and **Sequence Settings…**. Use the sequence list to create and open sequences and to change the show folder. See [Show folder and settings](../../chapter-seven-ipad/show-folder-and-settings.md) and [Sequencing on the iPad](../../chapter-seven-ipad/sequencing.md).
{% endtab %}

{% tab title="Linux" %}
The File menu is the same as on Windows.
{% endtab %}
{% endtabs %}

If live collaboration is turned on in **Preferences > Other**, the File menu also has a **Collaborate** submenu, as in the picture, to host or join a session. See [Live collaboration](../../chapter-six-advanced-features/live-collaboration.md).

### ![New Sequence icon](<../../../.gitbook/assets/file-menu-icon-new-sequence.png>) New Sequence

Create a new sequence: a musical sequence, an animation or an effect sequence. You can also press **Ctrl+N** (**Cmd+N** on a Mac). See New Sequence Page for more information.

{% content-ref url="new-sequence.md" %}
[new-sequence.md](new-sequence.md)
{% endcontent-ref %}

![First page of the new sequence wizard, What kind of sequence?, with the buttons Musical sequence, Animation and Effect sequence](<../../../.gitbook/assets/new-sequence-wizard.png>)

### ![Open Sequence icon](<../../../.gitbook/assets/file-menu-icon-open-sequence.png>) Open Sequence

To open an existing sequence, either use the Open Sequence icon, select **Open Sequence** from the File menu or press **Ctrl+O** (**Cmd+O** on a Mac). You will be presented with the **Choose sequence file to open** window. It starts in the folder you last used for a sequence in this show folder. Select the file to open:

| File type | What opens |
| --- | --- |
| .xsq | An xLights sequence. |
| .xml | A sequence from an old version of xLights. It becomes an .xsq file when you save it. |
| .fseq | The sequence that the FSEQ file was made from. |
| .xbkp | The autosave of a sequence. See [Backup and Recovery](backup-and-recovery.md). |

If the sequence uses a model that is not in your layout, the **Missing Model** window asks what should happen to its effects:

* **Move its effects to this model:** choose a model from the list. With **Do the same in other sequences** ticked, xLights remembers the old name and does this by itself the next time.
* **Choose where its effects go in the next step** opens a mapping window after all the missing models are listed.
* **Delete its effects**.

If more than seven models are missing, xLights suggests that you import the sequence instead. See [Import](../import.md). Models that you renamed in the layout are matched by themselves.

{% hint style="info" %}
**Sequence packages:** a package (.xsqz or .zip) holds a sequence together with its layout and media. On Windows and on a Mac you can double-click an .xsqz file to look at it. xLights unpacks it into a temporary show folder and opens it read-only, so it can't be saved and your own show folder is not touched. On the iPad you can also open an .xsqz file, and there your changes are saved back into the package.
{% endhint %}

### ![Open Sequence icon](<../../../.gitbook/assets/file-menu-icon-open-sequence.png>) Open Recent Sequence

To open a recently used sequence, select any item from this list.

### ![Save icon](<../../../.gitbook/assets/file-menu-icon-save.png>) Save Sequence

To save an open sequence, either use the Save icon, select **Save Sequence** from the File menu or press **Ctrl+S** (**Cmd+S** on a Mac). If the sequence has not been saved previously, you will be presented with the save window to enter the name for the sequence. xLights suggests the name of the music file.

![Save window with the title Choose filename to Save Sequence](<../../../.gitbook/assets/image (1165).png>)

The sequence must be saved in the show folder or in one of its subfolders.

{% hint style="info" %}
Save works on the tab you are on. On the **Layout** tab the menu item is called **Save Layout** and saves your layout and controllers. On the **Sequencer** tab it is called **Save Sequence**. A dot in front of a tab name means that it has unsaved changes.
{% endhint %}

By default, saving writes two files: the sequence (.xsq) and the FSEQ file that a player uses. The FSEQ file holds what has been rendered so far, so use **Render All** before you save a finished sequence. If you turn on **Render on Save** in [**Preferences > Sequences**](settings/sequences.md), all the effects on all the models are rendered each time you save. This is off by default.

Progress status messages are displayed on the last line of the window with a progress bar indicating the render progress.

![Bottom line of the xLights window during a render, with the status message, the progress bar and the file name](<../../../.gitbook/assets/file-menu-render-status-bar.png>)

When the sequence has completed saving, a message will be displayed on the last line indicating the name of the FSEQ file and how long the save process took. If the FSEQ file could not be updated, for example because the render was not complete, the message says so. Click **Render All** and save again.

If you click on the progress bar, a window opens and you can see the render progress of each model / model group.

![Rendering Progress window with a progress bar for each model](<../../../.gitbook/assets/file-menu-rendering-progress.png>)

One line is displayed for each model or Model group that is being rendered.

You can stretch and expand the window to see all the models.

If someone else changed the sequence file while you had it open, the **Sequence Changed by Someone Else** window asks what to do. Choose **Overwrite** to replace their version with yours, or **Save As...** to keep both. See [Sharing a show folder](../../chapter-six-advanced-features/sharing-a-show-folder.md).

### ![Save As icon](<../../../.gitbook/assets/file-menu-icon-save-as.png>) Save As Sequence

To save an open sequence with a different name, either use the Save As icon or select **Save Sequence As** from the File menu. You will be presented with the save window to enter the name for the sequence. The new sequence stays open, and later saves go to the new file. The FSEQ file is written in the same way as for Save Sequence, and the same messages are shown on the last line of the window.

### Close Sequence

To close the currently open sequence, select **Close Sequence** from the File menu. If the sequence has changed since it was last saved, you will be presented with a warning.

![Unsaved Changes window with the buttons Save, Don't Save and Cancel](<../../../.gitbook/assets/file-menu-unsaved-changes.png>)

Click on **Save** if you want to save your changes. If you click **Cancel** then you will be returned to the sequence. If you click **Don't Save**, the sequence will be closed without any sequence changes being saved.

### Preferences

![File menu with Preferences selected](<../../../.gitbook/assets/file-menu-preferences.png>)

The Preferences window allows the user to set all the global settings in xLights. The shortcut is **Ctrl+,** (**Cmd+,** on a Mac). These settings are stored in a file called settings.json in your user settings folder, so they are the same for all your show folders.

{% tabs %}
{% tab title="Windows" %}
`%APPDATA%\xLights\settings.json`
{% endtab %}

{% tab title="Mac" %}
`~/Library/Application Support/xLights/settings.json`

On a Mac, open Preferences from the **xLights** menu.
{% endtab %}

{% tab title="iPad" %}
The iPad app has its own settings, which are not shared with a computer. Tap the settings button in the sequence list. See [Show folder and settings](../../chapter-seven-ipad/show-folder-and-settings.md).
{% endtab %}

{% tab title="Linux" %}
`~/.config/xLights/settings.json`
{% endtab %}
{% endtabs %}

{% content-ref url="settings/" %}
[settings](settings/)
{% endcontent-ref %}

![Preferences window with the Backup page open](<../../../.gitbook/assets/file-menu-preferences-window.png>)

### Sequence Setting

![File menu with Sequence Settings selected](<../../../.gitbook/assets/file-menu-sequence-settings.png>)

The Sequence Settings window allows the user to edit all the settings for the currently open sequence. See Sequence Settings page for more information.

{% content-ref url="sequence-settings.md" %}
[sequence-settings.md](sequence-settings.md)
{% endcontent-ref %}

![Sequence Settings window with the Info / Media tab of an animation](<../../../.gitbook/assets/sequence-settings-info-animation.png>)

### Key bindings

![File menu with Key bindings selected](<../../../.gitbook/assets/file-menu-key-bindings.png>)

The **Edit Key Bindings** window allows you to change the keyboard shortcuts in xLights.

![Edit Key Bindings window with the list of shortcuts and the form for the selected one](<../../../.gitbook/assets/file-menu-edit-key-bindings.png>)

1. Find the action. Type part of its name, or a key, in **Search actions and keys**, or choose a tab next to **Show:**. Click a column header to sort the list.
2. Select the action and choose its key and the modifier keys: **Ctrl**, **Alt** and **Shift** (**Command**, **Option**, **Control** and **Shift** on a Mac).
3. Click **Save**.

The **Works In** column shows where a shortcut works: only on one tab, or on **Any tab**. A shortcut that is set twice is shown in red with "(duplicate)", because only one of the two can work. Use **Clear Shortcut** to free a key.

You can also add your own shortcuts:

| Button | The shortcut then... |
| --- | --- |
| **Add Effect** | Puts the effect you choose on the selected cells of the sequencer grid. |
| **Add Preset** | Puts the effect preset you choose on the grid. |
| **Add Effect Setting** | Changes settings of the selected effects, for example `T_TEXTCTRL_Fadein=1.00,T_TEXTCTRL_Fadeout=1.00` for a fade in and a fade out of one second. |

The shortcuts are kept in the file xlights\_keybindings.xml, in the show folder or in your user settings folder. Choose which with **Use Key Bindings From** in [**Preferences > Other**](settings/other.md). The default shortcuts are listed on [Keyboard Shortcuts](../../chapter-four-sequencer/shortcuts.md).

{% hint style="info" %}
**iPad:** **Help > Key Bindings…** shows the list of shortcuts. They can't be changed there.
{% endhint %}

### Export House Preview Video

The Export House Preview Video feature will "Play" the loaded sequence and create a video file (.mp4) of the House Preview, with the sound of the sequence. The House Preview window doesn't have to be open. The sequence must be rendered first, so use **Render All** if you are not sure.

![File menu with Export House Preview Video selected](<../../../.gitbook/assets/file-menu-export-house-preview-video.png>)

1. Choose the **Resolution**:

   * **Current House Preview size**
   * **1280 x 720 (HD)**, **1920 x 1080 (Full HD)**, **2560 x 1440 (QHD)** or **3840 x 2160 (4K UHD, best on YouTube)**
   * **Custom**, with your own **Width** and **Height**
2. Set the other options if you like. The preview on the right shows the result. Move the slider below it to see another moment of the sequence, and click **Refresh preview** to draw it again.
3. Click **Export...** and choose a name for the video.

![Export House Preview Video window with the size set to 1920 x 1080, the glow turned on and a preview of the house](<../../../.gitbook/assets/file-menu-export-house-preview-video-window.png>)

| Option | What it does |
| --- | --- |
| **Colour range** | Keep **Standard / TV**. It is right for YouTube, phones and browsers. **Full / PC** is for players that expect the full range. |
| **Add glow and colour grade** | Makes the lights glow and the colors stronger in the video. Pick a **Preset**: **Subtle**, **Showcase** or **Vivid**. If you change a slider below it, such as **Glow strength** or **Saturation**, the preset becomes **Custom**. |
| **Light size (Square/Smooth)** | Draws the lights of square and smooth models smaller or larger, from x0.50 to x4.00. |
| **Background image brightness (2D)** | Makes the background picture darker, so that the lights stand out. |

The video gets the size you choose, whatever the size of the House Preview on the screen. The codec and the bitrate are set in [**Preferences > Other**](settings/other.md).

{% hint style="info" %}
**iPad:** use **Tools > Export House Preview…**. Choose the resolution (up to 4K) and **Compressed (H.264)** or **High Quality (HEVC)**. The glow, light size and background options are not on the iPad. When the video is ready, you can share it or save it.
{% endhint %}

### ![Open Show Directory icon](<../../../.gitbook/assets/file-menu-icon-show-folder.png>) Select Show Folder

The show folder holds your layout, controllers and sequences. To change it, select **Select Show Folder** from the File menu, press **F9** or click the folder icon on the toolbar. You will be prompted to navigate to and select a folder.

Choose the folder that contains your xLights files (xlights\_networks.xml and xlights\_rgbeffects.xml), or an empty folder to start a new show. If the folder has other files but no xLights files, xLights asks whether you chose the right one.

{% hint style="info" %}
The first time you run xLights with no show folder set, it offers to create and use a default show folder at Documents/xLights so you can get started straight away. You can accept this default or choose a different folder. On a Mac, this is a hidden Documents folder that belongs to xLights, not the one you see in the Finder, so click **No** there and choose a folder yourself.
{% endhint %}

The **Show Folder** window has more options. To open it, go to the **Layout** tab and click the folder button at the bottom of the window, next to the name of the show folder. There you can:

* Choose another show folder with **Choose Folder...**.
* Use another folder only until you close xLights, with **Choose for This Session...**. The name of the show folder is then shown in bold orange, and **Back to Permanent Folder** returns to your normal folder.
* Keep a list of **Favorite Show Folders**, and switch between them.
* Choose a base show folder, to use the models and controllers of another show folder, if you turned this on in [**Preferences > View**](settings/view.md).

{% tabs %}
{% tab title="Windows" %}
Don't use a folder inside Program Files. Windows doesn't let xLights save there, so xLights refuses it.
{% endtab %}

{% tab title="Mac" %}
macOS lets xLights use only the folders that you have chosen in a file window. If xLights asks you to select the show folder or a media folder again, choose the same folder to give it access.
{% endtab %}

{% tab title="iPad" %}
Tap the settings button in the sequence list to change the show folder. See [Show folder and settings](../../chapter-seven-ipad/show-folder-and-settings.md).
{% endtab %}
{% endtabs %}

### ![Open Show Directory icon](<../../../.gitbook/assets/file-menu-icon-show-folder.png>) Recent Show Folder

The **Recent Show Folders** menu displays a list of previously selected show folders. If you select any of the items listed, your show folder will be changed to the selected folder.

![Recent Show Folders submenu with the list of show folders](<../../../.gitbook/assets/file-menu-recent-show-folders.png>)

**Favorite Show Folders** works in the same way, with the folders that you added as favorites in the **Show Folder** window.

### Backup

The Backup menu item allows you to manually trigger a backup of the show folder.

![File menu with Backup selected](<../../../.gitbook/assets/file-menu-backup.png>)

You will be presented with a message indicating where a backup will be created. Click **Yes** to proceed.\
Every time this step is executed, your sequences, layout, controllers and settings files are copied from your show folder into the Backup subfolder of your show folder. A new subfolder is created each time a backup is executed. Music, videos, pictures and FSEQ files are not copied.

{% content-ref url="backup-and-recovery.md" %}
[backup-and-recovery.md](backup-and-recovery.md)
{% endcontent-ref %}

{% hint style="success" %}
By default xLights backs up the key files at the start of a session when xLights is launched.
{% endhint %}

{% hint style="success" %}
Pressing F10 anytime, anywhere will back up your files for you and store them in a new folder with the date/time the backup was created in its name. You can press F10 as many times as you like and should do this at least once per sequencing session. If a sequence is open, its unsaved changes are written to its .xbkp file first, so they are part of the backup.
{% endhint %}

### Restore Backup

The Restore Backup window lets you choose a backup folder and copy files from it back into your show folder. Close the open sequence first.

![File menu with Restore Backup selected](<../../../.gitbook/assets/file-menu-restore-backup.png>)

The left list displays the available backup folders, newest first. The middle list displays the files to restore. The right list displays the controllers and models found in the selected backup folder.

![Restore Backup window with the list of backups, the files to restore, and the controllers and models of the selected backup](<../../../.gitbook/assets/file-menu-restore-backup-dialog.png>)

See [Backup and Recovery](backup-and-recovery.md#restore-backup) for the steps.

### Alternate Backup

The Alternate Backup function enables you to specify and use a different location to back your files up, other than the default location that the F10 backup functionality provides for. Use it for a copy on a USB stick or another drive.

Press **F11** or select this function from the File menu. The first time you use this function, you will be prompted for the location that you wish to back the files up to. Navigate to the required location and select the folder. The prompts after that are similar to the Backup functions.

![File menu with Alternate Backup selected](<../../../.gitbook/assets/file-menu-alternate-backup.png>)

Subsequently, pressing F11 will save the files to the specified location. You can change this location with **Alternative Backup Directory** in [**Preferences > Backup**](settings/backup.md).

{% hint style="info" %}
As with F10, the unsaved changes of an open sequence are written to its .xbkp file first and are part of the backup.
{% endhint %}

{% hint style="info" %}
**iPad:** there is no alternate backup.
{% endhint %}

### Git

Git is a free program that keeps every version of your files. Many people use it with a website such as GitHub, to have a copy away from home or to share a show. This submenu is only there when Git is installed on your computer. xLights looks for it when it starts.

![Git submenu of the File menu with Commit, Push and Pull](<../../../.gitbook/assets/file-menu-git.png>)

| Command | What it does |
| --- | --- |
| **Commit...** | Stores the present version of the files in your show folder. Type a short **Commit message** that says what you changed. The first time, xLights makes the show folder a Git repository (a folder that Git keeps the history of). |
| **Push** | Sends your commits to the server. |
| **Pull** | Gets newer commits from the server into your show folder. |

* Save your sequence and your layout first. A commit holds the files on the disk, not your unsaved changes.
* A commit takes in the subfolders too, with music, videos and FSEQ files. It leaves out the **Backup** folder and files larger than 100 MB.
* **Push** and **Pull** need a server. xLights has no window to set one up, so do that once with Git itself or with a program such as GitHub Desktop.
* If nothing has changed since the last commit, there is nothing to store. xLights may then say that the commit failed.

To share a show with other people, see also [Sharing a show folder](../../chapter-six-advanced-features/sharing-a-show-folder.md).

{% hint style="warning" %}
Use a private repository on the server. Your show folder can hold music and sequences that you bought, and the addresses of your controllers.
{% endhint %}

{% hint style="info" %}
**iPad:** there is no Git menu.
{% endhint %}

### Quit

To quit xLights, select **Quit** from the File menu or press **Alt+F4**. On a Mac, select **Quit** from the **xLights** menu or press **Cmd+Q**.

If you have a sequence open and the sequence data has not been saved since the last change, you will be presented with the Unsaved Changes window that is shown under [Close Sequence](#close-sequence).

### Mac only

* **Revert To...** goes back to an earlier state of the open sequence: **Last Saved**, or one of the earlier versions of the file that macOS has kept. It closes the sequence and opens the version you choose. If xLights asks about unsaved changes first, click **Don't Save**.
* **Open New xLights Instance** starts a second copy of xLights, for example to have two show folders open. **Open New Instance** in the menu of the xLights icon in the Dock does the same.
