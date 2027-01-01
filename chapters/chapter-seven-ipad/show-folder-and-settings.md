# Show Folder and Settings

The show folder on the iPad is the same kind of folder you use on a computer. It holds your layout, your controllers and your sequences. You can copy an existing one to the iPad, keep one in iCloud Drive, or start a new one.

## Choose a Show Folder

The first time you open the app, **Settings** opens by itself. Later, tap the folder with the gear at the top right of the sequence list.

![Settings with a show folder chosen at the top and one recent show folder below it](<../../.gitbook/assets/ipad-settings-show-folder.png>)

1. Under **Show Folder**, tap **Choose Show Folder...**. Once a folder is set, this reads **Change Show Folder...**.
2. In the file picker, open the folder that contains your show and confirm.
3. Tap **Done**. The new folder is not used until you do.

If you have no show yet, tap **Use Default Show Folder**. This makes a folder named xLights in the app's own storage. In the Files app it is under **On My iPad > xLights**.

| Option                    | What it does                                                                                    |
| ------------------------- | ----------------------------------------------------------------------------------------------- |
| **Switch Temporarily...** | Uses another folder until the next time the app starts. Your normal folder stays the saved one. |
| **Recent Show Folders**   | Tap one to switch, then tap **Done**. Swipe to remove one from the list.                        |

If you see **Possibly Incorrect Folder**, the folder you picked has files in it but none of the xLights show files. You probably picked the folder above or below the right one. Tap **Choose Another...**.

If you do not know where your show is, use **Tools > Search for Show Folders...**. It looks through the folders inside the one you pick. Tap a result to switch to it.

If the app shows **Access Expired**, iPadOS has dropped its permission for that folder. Tap **Choose Folder...** and pick the same folder again.

## Get Your Show onto the iPad

{% tabs %}
{% tab title="Windows" %}

**With iCloud Drive**

1. Install iCloud for Windows and turn on iCloud Drive.
2. Move or copy your show folder into iCloud Drive. Wait for the upload to finish.
3. In xLights on the computer, choose the folder in its new place with **File > Select Show Folder**.
4. On the iPad, choose the same folder from **iCloud Drive**.

**Without iCloud Drive**

Copy the show folder to a USB drive or a network share. Open it in the Files app on the iPad and copy it to **On My iPad > xLights**.

{% endtab %}

{% tab title="Mac" %}

**With iCloud Drive**

1. Move or copy your show folder into iCloud Drive in the Finder. Wait for the upload to finish.
2. In xLights on the Mac, choose the folder in its new place with **File > Select Show Folder**.
3. On the iPad, choose the same folder from **iCloud Drive**.

**Without iCloud Drive**

Connect the iPad with a cable and copy the show folder to xLights under **Files** in the Finder, or send it with AirDrop and save it to **On My iPad > xLights**.

{% endtab %}

{% tab title="iPad" %}

You can use any folder that the Files app can open, such as **On My iPad**, **iCloud Drive** or a USB drive. A folder on the iPad itself is the best choice when you will be away from Wi-Fi.

{% endtab %}

{% tab title="Linux" %}

Copy the show folder to a USB drive or a network share. Open it in the Files app on the iPad and copy it to **On My iPad > xLights**. Copy it back the same way when you are done.

{% endtab %}
{% endtabs %}

### Use One Show on the iPad and a Computer

* Work on one device at a time. Save and close the sequence on the first device, and let the sync finish before you open it on the second.
* If a sequence is open on another device, the iPad shows **Sequence Open Elsewhere**. Choose **Open Read-Only** to look at it, or **Cancel** and close it on the other device. Use **Open Anyway** only when you know that nobody else is editing it.
* If a file was changed by another device after you opened it, the iPad stops the save and shows **Changed by Someone Else**. For a sequence, choose **Overwrite** to replace the other version or **Save a Copy** to keep both. For the layout, the controllers and the effect presets you can also **Merge** the two versions.
* Keep music, videos and pictures inside the show folder or in a media folder, so that both devices can find them. **Tools > Cleanup File Locations...** collects files that are somewhere else.

### iCloud Badges

The badge next to a sequence shows where the file is.

| Badge                       | Meaning                                   |
| --------------------------- | ----------------------------------------- |
| None                        | The file is not in iCloud                 |
| Gray cloud                  | In iCloud and downloaded to this iPad     |
| Gray cloud with an arrow    | In iCloud, not downloaded yet             |
| Blue cloud with an arrow    | Downloading now                           |

Tapping a sequence that is not downloaded starts the download and then opens it. A large file on a slow connection may not arrive in time. Wait for the badge to change and tap again.

{% hint style="warning" %}
Before you leave Wi-Fi, use **Keep Downloaded** on the show folder in the Files app. Sequences need their music and media too, not only the .xsq file.
{% endhint %}

## Open a File from Files, Mail or AirDrop

Tap the file in the Files app, or share it to xLights.

| File  | What happens                                                                                                                                                             |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| .xsq  | A sequence. It opens with your current show folder.                                                                                                                      |
| .xsqz | A packaged sequence. It brings its own layout and media, so it opens even if you have no show folder. Saving writes your changes back into the package.                   |
| .xbkp | An autosave backup. The app shows **Opened a Backup File**. Use **Save As...** to turn it into a normal sequence.                                                         |

## Settings

Most settings on these pages work the same as on the desktop. Some start with a different value.

### Different from the Desktop

| Setting                  | iPad starts with | Desktop starts with |
| ------------------------ | ---------------- | ------------------- |
| **Render on Save**       | On               | Off                 |
| **Save FSEQ on save**    | Off              | On                  |
| **Render Cache**         | **Disabled**     | **Locked Only**     |
| **Maximum Cache Size**   | **50 MB**        | 20 GB               |

{% hint style="warning" %}
With these settings, saving on the iPad does not make an .fseq file. If you want one, turn on **Save FSEQ on save**, or use [Batch Render](controllers-and-playback.md#batch-render) before you send the show to a player.
{% endhint %}

### Show

The show folder itself is at the top of the first page. Below it are these pages.

| Page                 | What is on it                                                                                                                                                                           |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Media Folders**    | Extra folders for music, videos and pictures. Tap **Add Media Folder...**. Swipe to remove one.                                                                                         |
| **Base Show Folder** | A second show whose layout and controllers feed into this one. **Auto Update On Open** brings changes in each time. **Update From Base Now** does it once. Set the show folder first.     |
| **Backup**           | **Backup on Save** keeps a snapshot of the sequence each time you save, up to the 20 newest. **Back Up Show Folder on Open** backs up when the show opens. Both are off to begin with.     |

### Sequences

![The Saving and FSEQ Files page with Save FSEQ on save turned on and the folder and compression choices below it](<../../.gitbook/assets/ipad-settings-saving-fseq.png>)

**Saving and FSEQ Files**

| Setting                    | What it does                                                                                                                               |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **Render on Save**         | Must be on for a save to write the .fseq file. Turn it off for the fastest saves. The iPad renders your edits in the background either way. |
| **Save FSEQ on save**      | Writes the .fseq file each time you save. If the render is still running, the file is written when it finishes.        |
| FSEQ folder                | Where .fseq files go. The normal place is next to the sequence. Tap **Choose FSEQ Folder...** for another.                                  |
| **Compression**            | **Zstd (default)**, **Zlib** or **None**. Use **Zstd** unless you have a reason not to.                                                                             |
| **Zstd Level**             | 1 to 22. Starts at 2. Higher makes smaller files and takes longer.                                                                         |
| **Default Model Blending** | The model blending setting for new sequences                                                                                               |

The FSEQ folder and the compression choices appear only when **Save FSEQ on save** is on.

**Rendering**

| Setting                       | What it does                                                                                     |
| ----------------------------- | ------------------------------------------------------------------------------------------------ |
| **Low Definition Render**     | Renders very large models with less detail, to use less memory. Turn it on only if a very large show runs out of memory. It applies the next time you open a sequence. |
| **Render Cache**              | Keeps rendered effects so they do not have to be rendered again                                  |
| **Maximum Cache Size**        | How much storage the cache may use                                                               |
| **Bell on Render Completion** | Plays a sound when rendering is done                                                             |

### App

| Page              | What is on it                                                                                                                                                                    |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Collaboration** | **Live collaboration (beta)** lets you edit a sequence together with other people, on the same network or over SharePlay. See [Live Collaboration](../chapter-six-advanced-features/live-collaboration.md). It is off to begin with. Turning it on adds **Collaborate** to the sequencer and **Join Session** to the sequence list. **Bring In Others' Show Changes** loads layout, controller and preset changes that someone else saves in a shared show folder. It is on to begin with. |
| **Automation**    | Lets an AI assistant or another program work with the open sequence. It is off to begin with. Leave it off unless you use this.                                                                                           |
| **General**       | **Purge Download Cache at Startup**, **Hide Preset Previews**, **Model Rename Alias** (whether to add an alias when you match missing models as a sequence opens), and an optional contact email                                    |

Settings that affect how the grid looks and behaves are in the **View:** button of the sequencer. See [The View Button](sequencing.md#the-view-button). The autosave interval is in **Sequence Settings**.

## Back Up and Restore

**File > Back Up Show Folder...** copies the show files into a dated folder inside **Backup** in the show folder. Files of 30 MB or more are left out. The backups have the same layout as the ones from **File > Backup** on the desktop, so either one can restore the other's.

{% hint style="info" %}
A backup in the show folder does not help if you lose the iPad. Copy the show folder to a computer or another drive from time to time. Music, videos and pictures are not in these backups.
{% endhint %}

**File > Restore Backup...** brings files back.

![The Restore Backup sheet with a list of show folder backups](<../../.gitbook/assets/ipad-restore-backup.png>)

1. Choose a backup under **Show Folder Backups**.
2. Choose what to restore: **Configuration Files**, **Sequences** or some of each.
3. Tap **Restore**.

The app saves and closes the open sequence and makes a safety backup before it changes anything.

If a sequence is open, you also see **Sequence Snapshots**. These are the copies from **Backup on Save**. Restoring one only changes that sequence.

### After a Crash

While you edit, the app autosaves the sequence to an .xbkp file next to it, every 5 minutes unless you change it. Layout changes are autosaved too. If a newer autosave is found the next time you open the sequence or the show, the app asks if you want to use it.

## Logs and Help

* **Tools > View Log...** shows the log.
* **Tools > Package Logs...** makes a zip file with the logs, your layout, your controllers and the open sequence. Use it when a developer asks for your logs. Share it from the sheet that opens.
* The **Help** menu has the manual, tutorial videos, the forum, the Facebook group, the issue tracker and the Zoom room.
