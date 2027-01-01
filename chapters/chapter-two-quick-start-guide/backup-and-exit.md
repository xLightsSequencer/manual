# Backup and Exit

## Backup and Exit

Click on the **File** menu.

![The File menu with Backup and Alternate Backup highlighted](<../../.gitbook/assets/quickstart-menu-file-backup.png>)

The drop down list has options to back up files, close the sequence and quit xLights. Your menu may not have **Collaborate** and **Git**. They are there only if you turned on live collaboration and if Git is installed.

Click on the **Backup** option (or press **F10**). The backup process copies your sequences, the key xLights setup and the model definitions from your show directory and the folders inside it.

You can also click on **Alternate Backup** or press **F11** to back up to a different location, such as a USB drive. Choose that location first with **Alternative Backup Directory** in the [Backup](../chapter-five-menus/file/settings/backup.md) preferences.

{% hint style="warning" %}
This will not back up any images, pictures or media files, or files of 30 MB and larger.
{% endhint %}

A question is displayed with the name and location of the backup:

![The Backup question with the backup folder and the buttons Yes and No](<../../.gitbook/assets/quickstart-backup-confirm.png>)

Select **Yes** to accept. The backup is put in a folder with the date and time as its name, inside the folder "Backup" in your show folder.

{% hint style="info" %}
xLights also makes a backup each time it starts. Those folders end in "\_OnStart". To bring files back, close the sequence and choose **File > Restore Backup**. See [Backup and Recovery](../chapter-five-menus/file/backup-and-recovery.md).
{% endhint %}

Then, from the **File** menu again, click on **Close Sequence**. If the sequence has changes that you have not saved, the following message is displayed:

![The Unsaved Changes window with the buttons Save, Don't Save and Cancel](<../../.gitbook/assets/quickstart-sequence-unsaved-changes.png>)

Click on **Save** to save them.

Then quit xLights:

{% tabs %}
{% tab title="Windows" %}

Choose **File > Quit**, or press **Alt+F4**.
{% endtab %}

{% tab title="Mac" %}

Choose **Quit xLights** in the **xLights** menu, or press **Cmd+Q**.

If **F10** and **F11** change the sound volume instead of making a backup, hold the **fn** key as well.
{% endtab %}

{% tab title="iPad" %}

There is no command to quit. Choose **File > Close** (**Cmd+W**) to close the sequence.

Backups are in the same menu: **Back Up Show Folder…** and **Restore Backup…**. They have the same format as on a computer, so a backup made on one can be restored on the other.
{% endtab %}

{% tab title="Linux" %}

Choose **File > Quit**.
{% endtab %}
{% endtabs %}

If you have changed models, views or controllers and have not saved them, xLights asks when it closes, for example "Save Models, Views, and Perspectives changes?" or "Save Network Setup changes?". Click **Yes** to save.
