# Backup

## Backup

![The Backup page of Preferences](<../../../../.gitbook/assets/prefs-backup.png>)

{% hint style="info" %}
**iPad:** **Settings > Backup** has only two switches, both off by default. **Backup on Save** copies the sequence into the Backup folder of the show folder on each save and keeps the 20 most recent copies. **Back Up Show Folder on Open** copies the sequence and configuration files under 30 MB into a dated folder under Backup when the show folder is first opened. There is no purge setting, and no other backup folder can be chosen.
{% endhint %}

A backup copies the sequences, the layout, the controller setup, your keyboard shortcuts and the other xLights files. It does not copy audio, pictures, videos or FSEQ files, and it skips files larger than 30 MB.

### Backup On Save

With this setting activated, xLights will perform a backup (similar to a user pressing F10 to manually backup) each time the sequence is saved - when the user clicks on Save or Save As. It is off by default.

The existing files, including the saved sequence XSQ, will be backed up to the Backup folder in your show directory prior to the render executing and FSEQ file being created.

### Backup On Launch

With this setting activated, xLights will perform a backup (similar to a user pressing F10 to manually backup) each time xLights is launched, and each time you switch to another show folder. It is on by default. The existing files will be backed up to the Backup folder in your show directory, before you can change anything. The Backup sub directory created will have a suffix of ‘\_OnStart’ added to the folder name.

![Backup folders named by date and time, one of them ending in _OnStart](../../../../.gitbook/assets/base64740e22b7264dec50.png)

### Backup Subfolders

When selected, backups are made of all relevant files both in the show directory as well as any sub-directories (excluding folders named Backup). It is on by default.

### Purge Backups <a href="#purge-backups-older-than" id="purge-backups-older-than"></a>

This drop-down sets how long xLights will keep backups. With **Never** selected (the default) xLights will not delete any backups. **Older than 360 days**, **90 days**, **30 days** and **7 days** will delete backup folders older than the selected length. This helps to clear out older files and free up space.

xLights deletes the old backups when it starts, and as soon as you change this setting.

![The Purge Backups list](<../../../../.gitbook/assets/prefs-backup-purge.png>)

### Backup Directory

![Backup Directory with Use Show Folder ticked](<../../../../.gitbook/assets/prefs-backup-directory.png>)

This defines the location where the backup folder (Backup on Save/Launch or F10) will be saved. If the **Use Show Folder** checkbox is selected (the default) the backup files will be saved in the current show folder. If this is unchecked and a folder path is specified all the backup files will be saved to that location. If this folder doesn't exist (move computers or remove a hard drive) the backup directory will default back to the show directory.

![Backup Directory with Use Show Folder cleared and another folder chosen](<../../../../.gitbook/assets/prefs-backup-directory-custom.png>)

### Alternative Backup Directory

![Alternative Backup Directory with a folder chosen](<../../../../.gitbook/assets/prefs-backup-alternative-directory.png>)

This is the location where the Alternative backups will be saved. This is manually triggered with F11 or **File > Alternate Backup**. This Backup function is intended as a secondary backup location, like an external hard drive or NAS device. By default the location is not set and xLights will prompt you for a folder the first time you do an Alternate Backup. To set it here, choose the desired folder or drive location.

{% hint style="info" %}
**Mac:** macOS only lets xLights use folders that you have chosen yourself. Choose backup folders with the button beside the path instead of typing the path. If xLights asks you to reselect a backup folder, choose the same folder again.
{% endhint %}

See [Backup and Recovery](../backup-and-recovery.md) for how to restore a backup.
