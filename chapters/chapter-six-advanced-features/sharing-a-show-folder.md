# Sharing a Show Folder

There are two ways to share, and you can use both:

* **A base show folder**: several of your shows use the same controllers and models. For example, Halloween and Christmas have the same house.
* **One show folder for several people or computers**: the show folder is on a network drive or in a cloud folder, such as Dropbox, iCloud Drive, OneDrive, Google Drive or Syncthing.

If you want to edit the same sequence with someone at the same moment, use [Live Collaboration](live-collaboration.md) instead.

## Base Show Folder

You keep the shared controllers and models in one show folder, the base. Each of your other shows takes them from there. Change something in the base, and every show can bring in the change.

![The Show Folder window with the Base Show Folder section](<../../.gitbook/assets/prefs-base-show-folder.png>)

### Set It Up

{% tabs %}
{% tab title="Windows" %}

1. Open **File > Preferences...**, click **View** and turn on **Enable Base Show Folder Settings**.
2. Open the show that must use the base.
3. On the **Layout** tab, click the name of the show folder below the layout preview. The **Show Folder** window opens.
4. Under **Base Show Folder**, click **Choose Folder...** and choose the show folder that holds the shared controllers and models.
5. Tick **Update from the base show folder each time the show folder opens** if you want changes to come in by themselves.
{% endtab %}

{% tab title="Mac" %}

1. Open **Preferences...** from the **xLights** menu, click **View** and turn on **Enable Base Show Folder Settings**.
2. Open the show that must use the base.
3. On the **Layout** tab, click the name of the show folder below the layout preview. The **Show Folder** window opens.
4. Under **Base Show Folder**, click **Choose Folder...** and choose the show folder that holds the shared controllers and models.
5. Tick **Update from the base show folder each time the show folder opens** if you want changes to come in by themselves.
{% endtab %}

{% tab title="iPad" %}

1. Open the show that must use the base.
2. Open **Settings** and tap **Base Show Folder**. There is no preference to turn on first.
3. Tap **Choose Base Show Folder…** and choose the folder that holds the shared controllers and models.
4. Turn on **Auto Update On Open** if you want changes to come in by themselves.
5. Tap **Done**.
{% endtab %}

{% tab title="Linux" %}

1. Open **File > Preferences...**, click **View** and turn on **Enable Base Show Folder Settings**.
2. Open the show that must use the base.
3. On the **Layout** tab, click the name of the show folder below the layout preview. The **Show Folder** window opens.
4. Under **Base Show Folder**, click **Choose Folder...** and choose the show folder that holds the shared controllers and models.
5. Tick **Update from the base show folder each time the show folder opens** if you want changes to come in by themselves.
{% endtab %}
{% endtabs %}

### Bring In Changes

Click **Update Now** in the **Show Folder** window. On the iPad, tap **Update From Base Now**.

An update brings in the controllers, models, model groups and 3D objects of the base show folder. If this show has its own controller, model or group with the same name, xLights asks if you want the version from the base. Save the layout afterwards.

The effect presets of the base need no update. You find them under **From Base** in the list of effect presets.

Things that came from the base are linked to it. You cannot change their settings in this show. Change them in the base show folder, or unlink them.

To work on the base itself, click **Switch for This Session**. The base show folder is then your show folder until you close xLights.

### Unlink

Unlinking makes something a normal part of this show. You can change it here, and it is no longer updated from the base.

* **The layout preview**: right-click a model and choose **Unlink from base show folder**.
* **The list of models**: right-click and choose **Unlink Models from Base Show Folder**, or **Unlink Group from Base Show Folder** for a group. The list of 3D objects has **Unlink Models from Base Show Folder** too.
* **The list of controllers**: right-click and choose **Unlink from Base Show Folder**.

### Promote

Promoting does the opposite. It copies something from this show into the base show folder, so that your other shows can use it.

1. Select the models, groups, objects or controllers.
2. Right-click and choose **Promote to Base Show Folder**. In the list of models it is called **Promote Models to Base Show Folder** or **Promote Group to Base Show Folder**. You only see it when a base show folder is set.
3. Read the list. It shows what will be copied, what comes along because your selection depends on it, and which copies in the base will be replaced. If you promote a group, the models in it come along.
4. Confirm, and save the layout to keep the links.

{% hint style="info" %}
**iPad:** In the layout editor, touch and hold an item and choose **Unlink from Base Show Folder** or **Promote to Base Show Folder**. 3D objects only have **Promote to Base Show Folder**.
{% endhint %}

## Several People in One Show Folder

Put the show folder where everyone can reach it and let everyone open it in xLights. You can use Windows, Mac, Linux and iPad together. There is nothing to turn on.

These rules keep you out of trouble:

* Do not work in the same sequence at the same time. xLights cannot merge two versions of a sequence.
* You can work on the layout, the controllers and the effect presets at the same time. xLights merges those.
* Save often. Others only get what you have saved.
* With a cloud folder, wait until it has finished syncing before you open the show on another computer.

### See What Others Are Doing

If you open a sequence that someone else has open, xLights shows **Sequence Open Elsewhere** with their name and computer. Choose **Cancel** and ask them to close it. **Open Anyway** can cost one of you your changes. The iPad can also open it with **Open Read-Only**, so that you can look but not save over it.

While someone has layout or controller changes that they have not saved, you see their name in orange in the status bar. On the iPad it is in the layout editor.

### Changes Come In by Themselves

When someone saves the layout, the controllers or the effect presets, xLights brings in their changes while you work. Your own unsaved changes stay. It waits while you play a sequence, drag something or have a window open.

![The blue notice in the status bar that says who updated the layout, with Review and Dismiss](<../../.gitbook/assets/merge-banner.png>)

A blue notice in the status bar tells you who changed what. If you both changed the same thing, it says that a change needs your decision. Click **Review...** to choose. If you do not choose now, xLights asks when you save.

{% hint style="info" %}
**iPad:** The notice has a **Review** button. To bring in changes only when you save, turn off **Settings > Collaboration > Bring In Others' Show Changes**.
{% endhint %}

### Choose What to Keep

The **Merge Changes** window lists only the things that you both changed. Everything else is already merged.

![The Merge Changes window with one conflict selected and both versions shown](<../../.gitbook/assets/merge-changes.png>)

1. Select a line. Below the list you see **Mine**, **Theirs (saved on disk)** and **Before either change**.
2. Choose **Keep Mine** or **Keep Theirs**. For some changes you can also choose **Keep Both**.
3. Do the same for the other lines. **Keep Mine for All** and **Keep Theirs for All** do it in one click.
4. Click **Save** or **Apply** when every line has a choice. **Cancel** changes nothing.

If someone deleted a model that has effects in the sequence you have open, you get other choices:

| Choice | What happens |
| --- | --- |
| **Keep Model** | The model and its effects stay. |
| **Delete Model & Effects** | The model goes, and so do its effects in this sequence. |
| **Map Effects To...** | The model goes, and its effects move to a model or group that you choose. |

{% hint style="info" %}
**iPad:** The buttons are **All Mine** and **All Theirs**, and you finish with **Apply** or **Save**.
{% endhint %}

### When You Save

If a file was changed since you opened it and the change has not come in yet, xLights asks what to do.

**Layout, controllers and effect presets**: the window is **File Changed by Someone Else**.

| Button | What it does |
| --- | --- |
| **Merge** | Keeps their changes and yours. This is the one to use. |
| **Overwrite** | Replaces their changes with yours. |
| **Save Mine as a Copy** | Leaves the file as it is and saves your version next to it. |
| **Cancel** | Saves nothing. |

**Merge** is missing when xLights does not know which version you started from.

**Sequences**: the window is **Sequence Changed by Someone Else**. Sequences cannot be merged. Choose **Save As...** to keep both versions, or **Overwrite** to replace theirs with yours.

{% hint style="info" %}
**iPad:** For the layout, controllers and effect presets, the window is called **Changed by Someone Else**, and the third button is **Save a Copy**.
{% endhint %}

### Conflicted Copies

When two computers save the same file before the cloud service has synced, the service keeps both and gives one a name such as "conflicted copy". xLights looks for these when it opens the show folder. It recognizes copies of the layout, controller and effect preset files made by Dropbox, iCloud, OneDrive, Google Drive and Syncthing.

| Button | What it does |
| --- | --- |
| **Merge** | Puts the changes of both files together. If both changed the same thing, you choose. |
| **Ignore** | Leaves the copy alone and does not ask about it again. |
| **Not Now** | Asks again the next time you open the show folder. |

After a merge, the copy and your previous file are in the backup folder of the show, in case you need them.

## Keep Versions with Git

Git is a separate program that keeps every version of your files and can copy them to a server. If it is installed on your computer, the desktop **File** menu has a **Git** submenu. If you do not see it, xLights did not find git.

| Choice | What it does |
| --- | --- |
| **Commit...** | Records the show folder as it is now, with a short message from you. The first time, it also sets up git in the show folder. The Backup folders and files over 100 MB are left out. |
| **Push** | Sends your commits to the server. |
| **Pull** | Gets the commits that others pushed. |

xLights does not set up the server. Do that once with git itself before you use **Push** and **Pull**. Save your work before you choose **Commit...**, because only saved files are recorded. Use a private place on the server, because the show folder can hold music and sequences that you bought. See [Git](../chapter-five-menus/file/README.md#git).

{% hint style="info" %}
**iPad:** The app has no git commands.
{% endhint %}

## Related Pages

* [Directories](../chapter-four-set-up/directories.md) explains the show folder and the media folders.
* [Backup and Recovery](../chapter-five-menus/file/backup-and-recovery.md) explains how to get an older version back.
* [Show Folder and Settings](../chapter-seven-ipad/show-folder-and-settings.md) explains how to use one show on an iPad and a computer.
