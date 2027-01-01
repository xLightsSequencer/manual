# Backup and Recovery

## Backup

Backing up your critical files and sequences should be done regularly – as good practice.

What should be backed up? Anything you require to run your show, but in particular your sequences, your media files and your user specific xLights configuration files.

![File menu with Backup selected](<../../../.gitbook/assets/file-menu-backup.png>)

The xLights configuration files are located in your show folder and are: xlights\_networks.xml, xlights\_rgbeffects.xml, xlights\_effectpresets.json and xlights\_keybindings.xml. The key bindings can be in your user settings folder instead, and are then backed up from there.

{% hint style="success" %}
By default xLights backs up the key files at the start of a session when xLights is launched.
{% endhint %}

The files are saved in a subfolder with a timestamp and ‘\_OnStart’ suffix.

![Backup folder with subfolders named after the date and time, ending in _OnStart](../../../.gitbook/assets/base64cb1936fe71100ffd.png)

It will also create a backup when the show folder is changed. If you have enabled **Backup On Save**, it will also take a snapshot after every Save operation. These settings are in [**Preferences > Backup**](settings/backup.md), where you can also choose another backup folder and have old backups removed.

{% hint style="success" %}
Pressing F10 anytime, anywhere will back up your files for you and store them in a new folder with the date/time the backup was created in its name. You can press F10 as many times as you like and should do this at least once per sequencing session. If a sequence is open, its unsaved changes are written to its .xbkp file first, so they are part of the backup. This is not done for the layout, so save the layout before you press F10.
{% endhint %}

Alternatively, from the File menu, select **Backup**.

You will be presented with a message indicating where a backup will be created. Click **Yes** to proceed.

![The Backup question with the backup folder and the buttons Yes and No](<../../../.gitbook/assets/backup-question.png>)

Every time this step is executed, a copy will be created in the Backup subfolder of your show folder. A new subfolder is created each time a backup is executed.

| In the backup | Not in the backup |
| --- | --- |
| Sequences (.xsq and old .xml) and their autosaves (.xbkp), layout, controllers, effect presets, key bindings and mapping files, up to 30 MB each. Files in subfolders are included unless you turn off **Backup Subfolders** in the preferences. | Music, videos and pictures, FSEQ files, and any file over 30 MB. |

{% hint style="info" %}
**F11** (**File > Alternate Backup**) makes the same backup in a folder that you choose, for example on another drive. See [Alternate Backup](README.md#alternate-backup).
{% endhint %}

{% hint style="success" %}
It is a good practice to also separately back up any files that you may have used as inputs to your sequences such as LSP, LOR, Papagayo files that you imported, media files that you may have amended with Audacity, GIF or JPEGs etc. You may also wish to back up any FSEQ files, though these can be recreated by rendering and saving the sequence again.
{% endhint %}

Backing up the show folder (and media folder if it is different) to an alternate location is the simplest way to ensure that you have the files required.

{% hint style="info" %}
**iPad:** use **File > Back Up Show Folder…**. The backup goes into the same Backup folder in the show folder, so a computer that uses this show folder can restore it too. **Back Up Show Folder on Open** and **Backup on Save** are off until you turn them on under **Settings > Backup**. There is no alternate backup. See [Show folder and settings](../../chapter-seven-ipad/show-folder-and-settings.md).
{% endhint %}

## Recovery

To summarize the backup functionality:

* When xLights starts up, a folder timestamp\_OnStart is created and the files listed above are backed up there.
* When F10 / F11 is pressed, a folder (timestamp) is created in the show/alternate location and the above files are backed up there (referred to as an on demand save).
* Every few minutes (3 by default), the open sequence is saved to an autosave file: xxx.xbkp next to the sequence xxx.xsq, or \_\_.xbkp in the show folder for a new unnamed sequence. This only happens if there have been any changes since the last autosave or save, and not while the sequence is playing. Change the time, or turn it off, with **Auto Save Interval** in [**Preferences > Sequences**](settings/sequences.md).
* At the same interval, unsaved changes to the layout and the effect presets are saved to autosave files in the .xlights subfolder of the show folder. Each computer that uses the show folder has its own.

An autosave is removed when you save normally.

### After a crash

If xLights finds an autosave with changes that were never saved, it asks about it in the **Unsaved Changes Found** window, when you open the show folder or the sequence. Click **Yes** to use the autosave, or **No** to keep the file as you last saved it.

If someone else, or another app, changed the file after your autosave was made, xLights shows **Autosave and Someone Else's Changes** instead:

* **Merge** keeps their changes and yours. It is only offered for the layout and the effect presets, and only when the two can be combined.
* **Save Autosave as a Copy** leaves the file as it is and saves your changes in a separate file.
* **Restore Anyway** replaces their changes with your autosave.
* **Ignore** leaves the file as it is.

See [Sharing a show folder](../../chapter-six-advanced-features/sharing-a-show-folder.md).

You can also open an autosave yourself: use **File > Open Sequence** and choose the type **Sequence Backups**. When you save it, it replaces the .xsq file with the same name. To keep both, use **File > Save Sequence As**.

### Restore Backup

Close the open sequence first. If you need to recover, use **File > Restore Backup**.

![File menu with Restore Backup selected](<../../../.gitbook/assets/file-menu-restore-backup.png>)

![Restore Backup window with the list of backups, the files to restore, and the controllers and models of the selected backup](<../../../.gitbook/assets/file-menu-restore-backup-dialog.png>)

Select the backup folder from the left list, which has the newest backup at the top, and tick which files to restore. The right list displays the controllers and models found in the selected backup folder.

On the **Controllers and Layout** tab, all the files are ticked at first:

* **xlights\_networks.xml** contains the controllers.
* **xlights\_rgbeffects.xml** contains the layout, models, previews and views.
* **xlights\_keybindings.xml** contains the keyboard shortcut settings.
* **xlights\_effectpresets.json** contains the effect presets.

The **Sequences** tab can be used to restore sequence files. None are ticked at first.

![Sequences tab of the Restore Backup window with a list of sequence files to tick](<../../../.gitbook/assets/restore-backup-sequences.png>)

Click the **Restore** button to start the restore process, and confirm.

![Bottom of the Restore Backup window with the backup folder and the buttons Restore and Cancel](<../../../.gitbook/assets/restore-backup-button.png>)

{% hint style="warning" %}
Restoring replaces the current versions in your show folder, and it cannot be undone. Untick the files that you want to keep, or press F10 first to back up what you have now.
{% endhint %}

The list shows the backups in your normal backup folder. To get files back from an alternate backup, copy them into the show folder yourself while xLights is closed.

{% hint style="info" %}
**iPad:** use **File > Restore Backup…**. It also lists backups made on a computer. The iPad saves and closes the open sequence, and makes a safety backup before it restores. If **Backup on Save** is on, you can also go back to an earlier snapshot of the open sequence.
{% endhint %}
