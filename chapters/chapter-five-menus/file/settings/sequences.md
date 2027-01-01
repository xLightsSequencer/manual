# Sequences

## Sequences

![The Sequences page of Preferences](<../../../../.gitbook/assets/prefs-sequences.png>)

{% hint style="info" %}
**iPad:** Some of these settings are in **Settings**, under **Saving and FSEQ Files**, **Rendering** and **Media Folders**, and their defaults are different. See [On the iPad](#on-the-ipad) at the end of this page.
{% endhint %}

## Saving

### Auto Save Interval

The Auto Save functionality creates a copy of your working sequence beside the sequence file. By default, the open sequence will be saved every 3 minutes and will create or override a file ‘XXX.xbkp’ where ‘XXX’ is the name of your sequence. You can use this menu to change the timeframe this occurs at (3, 5, 10, 15 or 30 minutes) or to disable it. Auto Save does not change your XSQ file. A new sequence that you have not saved yet goes to a file named ‘\_\_.xbkp’ in the show folder. The ‘.xbkp’ files are also included when you back up with F10 or F11.

![The Auto Save Interval list](<../../../../.gitbook/assets/prefs-sequences-auto-save.png>)

To recover your sequence from the last autosave after an unexpected error, open the sequence as normal. If the autosave is newer than the sequence file, xLights offers to open it instead. You can also open an autosave yourself: choose **File > Open Sequence**, set the file type to **Sequence Backups (\*.xbkp)** and select the file. When you save, xLights writes over the XSQ file of the same name. Then click on Render All.

### Render on Save

When this is on, xLights renders all the effects of all the models and groups each time you save, before it writes the FSEQ file. This makes saving slow. It is off by default, and most users do not need it, because xLights renders effects as you edit them.

When it is off, a save writes what has been rendered so far. If you are not sure that everything is rendered, use Render All and then save to create an up to date FSEQ file.

### Save FSEQ File On Save

This will save the current rendered data to the FSEQ file on save. If this setting is disabled, the user will have to perform a Render All after opening a sequence. Turning it off also turns off **Render on Save**. It is recommended that this setting always remain checked (enabled), which is the default. xLights shows a warning if you turn it off.

### FSEQ Version

![The FSEQ Version list](<../../../../.gitbook/assets/prefs-sequences-fseq-version.png>)

FSEQ is the file format that players such as FPP use. Keep the default unless a device needs another one.

| Version | Description |
| --- | --- |
| **V1** | The "original" format. It holds all the channel data with no compression, so files can be very large. Use it only for a device that cannot read V2 files, such as a player with FPP 2.5 or older. |
| **V2 ZSTD** | Compressed with ZSTD. |
| **V2 Uncompressed** | The V2 format with no compression. |
| **V2 ZLIB** | Compressed with ZLIB, for devices that cannot read ZSTD. |
| **V2 ZSTD/sparse** (Default) | Compressed with ZSTD. It also leaves out channels that the sequence does not use, which gives the smallest files. |

### FSEQ Directory

![FSEQ Directory with Use Show Folder ticked](<../../../../.gitbook/assets/prefs-sequences-fseq-directory.png>)

This defines where xLights will save FSEQ files. The FSEQ files are the raw sequence data for each sequence. If **Use Show Folder** is 'checked' xLights will use the current show folder. If 'unchecked' xLights will use the set folder path. If this folder doesn't exist (move computers or remove a hard drive) the FSEQ directory will default back to the show directory.

## Rendering

### Low Definition Render

When enabled, models such as matrixes can be set to render at a smaller resolution to help lower render times during sequencing. Set how much smaller with the **Low Definition Factor** property of the model on the Layout tab. It is off by default. Turn it off before you make the final FSEQ file.

### Render Cache

![The Render Cache list](<../../../../.gitbook/assets/prefs-sequences-render-cache.png>)

Render Cache allows xLights to render an effect or group of effects once and then save the individual frames in memory (and on disk) so it doesn't need to render the frames again. This can speed up render times, as xLights does not need to re-render unchanged effects.

* **Enabled** - caches all effects that can be cached.
* **Locked Effects Only** - caches only the effects you have locked. This is the default.
* **Disabled** - does not use a cache.

### Maximum Render Cache Size

The most disk space the render cache may use, from 100 MB to 200 GB, or **Unlimited**. The default is 20 GB.

### Render Cache Directory

This defines where the render cache files are saved on disk. If **Use Show Folder** is 'checked' xLights will use the current show folder. If 'unchecked' and a folder path is specified all the Render Cache data will be saved to that location. If this folder doesn't exist (move computers or remove a hard drive) the Render Cache directory will default back to the show directory.

![Render Cache Directory with Use Show Folder ticked](<../../../../.gitbook/assets/prefs-sequences-render-cache-directory.png>)

{% hint style="info" %}
To empty the render cache, use **Tools > Purge Render Cache**.
{% endhint %}

## New Sequences

### Default Model Blending

When enabled (the default), the Model Blending option in the sequence settings dialog will be enabled when creating a new sequence.

### Default View

![The Default View list](<../../../../.gitbook/assets/prefs-sequences-default-view.png>)

Select the View that is chosen at first on the **View** page when you create a new sequence. If you leave it empty or select **Master View**, **All Models** is chosen.

### Default Sequence Duration and FPS

The default length and frame rate (fps) of a new sequence are not set in Preferences. Set them with the **Set Default** buttons beside **Sequence Duration** and **Sequence Timing** on the **Info / Media** tab of [Sequence Settings](../sequence-settings.md). The duration applies to animation and effect sequences (media sequences take their length from the audio file). The frame rate gets the **Default** mark in the [new sequence wizard](../new-sequence.md).

## Media/Resource Directories

![The Media/Resource Directories list with one folder added](<../../../../.gitbook/assets/prefs-sequences-media-directories.png>)

This defines where xLights will search for audio/picture/video files. This should only be set if the audio/picture/video files are **not** stored in the current show folder or a sub-directory of the current show folder. The show folder is always searched, so it is not in the list. Click **Add** to add a folder, or select one and click **Remove**.

{% hint style="info" %}
**Mac:** macOS only lets xLights read folders that you have chosen. Adding a folder here gives xLights permission to read it. If media in a folder can no longer be found, remove the folder and add it again.
{% endhint %}

## On the iPad

| Setting | Where on the iPad | Default |
| --- | --- | --- |
| Render on Save | **Settings > Saving and FSEQ Files** | On |
| Save FSEQ on save | **Settings > Saving and FSEQ Files** | Off |
| FSEQ folder | **Settings > Saving and FSEQ Files** | Next to the sequence |
| Compression (Zstd, Zlib or None) and Zstd Level | **Settings > Saving and FSEQ Files** | Zstd, level 2 |
| Default Model Blending | **Settings > Saving and FSEQ Files** | Enabled |
| Low Definition Render | **Settings > Rendering** | Off |
| Render Cache | **Settings > Rendering** | Disabled |
| Maximum Cache Size | **Settings > Rendering** | 50 MB |
| Media folders | **Settings > Media Folders > Add Media Folder...** | None |
| Autosave | **Sequence Settings > Render** | Every 5 minutes |

On the iPad, an FSEQ file is written on save only when both **Render on Save** and **Save FSEQ on save** are on. The files are always sparse V2 files. There is no setting for the default view.
