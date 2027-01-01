# Upgrade

Installing a new version does not change your show: your layout, controllers and sequences are kept in the show and media folders, not with the program. Still, make a backup first.

### Backup

{% tabs %}
{% tab title="Windows" %}

1. Save your work. **Ctrl+S** saves the tab you are on, so press it on the **Layout** tab and again on the **Sequencer** tab. Saving on the **Layout** tab also saves your controllers.
2. Choose **File > Backup** or press **F10**.

To back up to a second place, such as an external drive, choose **File > Alternate Backup** or press **F11**.

{% endtab %}

{% tab title="Mac" %}

1. Save your work. **Cmd+S** saves the tab you are on, so press it on the **Layout** tab and again on the **Sequencer** tab. Saving on the **Layout** tab also saves your controllers.
2. Choose **File > Backup** or press **F10**. On many Mac keyboards you have to hold **fn** as well.

To back up to a second place, such as an external drive, choose **File > Alternate Backup** or press **F11**.

{% endtab %}

{% tab title="iPad" %}

1. Save the open sequence.
2. Choose **File > Back Up Show Folder…** and tap **Back Up**. Swipe down from the top edge of the screen if you don't see the menu bar.

The backup goes into the `Backup` folder in your show folder, in the same form as a backup made on a computer. There is no alternate backup on the iPad.

{% endtab %}

{% tab title="Linux" %}

1. Save your work. **Ctrl+S** saves the tab you are on, so press it on the **Layout** tab and again on the **Sequencer** tab. Saving on the **Layout** tab also saves your controllers.
2. Choose **File > Backup** or press **F10**.

To back up to a second place, such as an external drive, choose **File > Alternate Backup** or press **F11**.

{% endtab %}
{% endtabs %}

{% hint style="danger" %}
Before you install any new release, it is very good practice to back up your key xLights files. xLights does this each time it starts, unless you turned it off: check that **Backup On Launch** is ticked on the **Backup** page of **File > Preferences** (on a Mac, Preferences is in the **xLights** menu, **Cmd+,**).

On the iPad, this is off until you turn on **Settings > Backup > Back Up Show Folder on Open**.
{% endhint %}

![Backup page of the Preferences dialog with Backup On Launch ticked](<../../.gitbook/assets/prefs-backup-on-launch.png>)

A backup holds what was last saved. Changes that you haven't saved yet are not in it. Music, pictures, videos and rendered (.fseq) files are not in it either, and files over 30 MB are left out, so keep your own copy of those.

The [Backup preferences](../chapter-five-menus/file/settings/backup.md) page explains the other settings, such as where backups go and how long they are kept. [Backup and Recovery](../chapter-five-menus/file/backup-and-recovery.md) explains what is saved and how to get it back.

### Keep a History with Git

If you already use Git, xLights can keep a history of your show folder with it. This is optional and does not replace a backup. The menu **File > Git** is only there if Git is installed on your computer. It is not on the iPad.

| Menu item | Description |
| --- | --- |
| **Commit...** | Asks for a message and stores the current state of the files in the show folder. The first time, it also sets up Git in this folder. The `Backup` folder and files over 100 MB are not included. |
| **Push** | Sends the stored changes to your Git server. |
| **Pull** | Gets changes from your Git server. |

Save your work before you choose **Commit...**. **Push** and **Pull** only work if you have connected the folder to a Git server yourself. xLights does not do that for you. xLights does not load the changed files by itself after a **Pull**. Close xLights and open it again to see them.

### Install the New Version

{% tabs %}
{% tab title="Windows" %}

**From the Microsoft Store:** the Store updates xLights by itself. To update right away, open the Microsoft Store and look on its **Library** page.

**With the installer:** xLights looks for a new version each time it starts. You can also choose **Help > Check for Updates**. When there is one, the **xLights Update** window opens:

* **Download** gets the installer, then closes xLights and starts the installer. Install to the same folder as before.
* **Skip This Version** stops the reminder for this version. The button isn't there if your version is more than 6 months behind.
* **Remind Me Later** asks again the next time xLights starts.

If you use the Microsoft Store version, **Help > Check for Updates** only tells you that updates are automatic.

{% endtab %}

{% tab title="Mac" %}

The App Store updates xLights. To update right away, open the App Store and look on its **Updates** page. xLights itself has no **Check for Updates** on a Mac.

{% endtab %}

{% tab title="iPad" %}

The App Store updates xLights, like your other apps.

{% endtab %}

{% tab title="Linux" %}

xLights looks for a new version each time it starts. You can also choose **Help > Check for Updates**. When there is one, the **xLights Update** window opens. **Download** gets the new AppImage and tells you where it was saved, in the temporary folder. Move it to where you keep xLights, make it executable, and use it in place of the old one.

{% endtab %}
{% endtabs %}

### If Something Went Wrong

Choose **File > Restore Backup**, pick a backup, and choose the files to bring back. On the iPad, it is **File > Restore Backup…**.
