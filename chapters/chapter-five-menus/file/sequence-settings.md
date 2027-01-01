# Sequence Settings

## Sequence Settings

![Sequence Settings toolbar icon](<../../../.gitbook/assets/sequence-settings-icon.png>)

Select **Sequence Settings** from the File menu. This screen can also be accessed by clicking on the button of the toolbar. The Sequence Settings screen has seven tabs:

| Tab | What it is for |
| --- | --- |
| [**Info / Media**](#infomedia) | Type, music, length and frame rate of the sequence. |
| [**Meta Data**](#metadata) | Author, song and artist, and the files that effects were imported from. |
| [**Timings**](#timings) | Add, import and delete timing tracks. |
| [**Media**](#images) | The pictures, videos, shaders and other files that the sequence uses. |
| [**Faces**](#faces) | Faces made of pictures that belong to this sequence. |
| [**Data Layers**](#data-layers) | Channel data from other sequencers, and the render mode. |
| [**Audio Tracks**](#alternate-audio) | The main audio and extra audio tracks. |

Changes are made as you go. **Done** closes the window. Save the sequence afterward to keep the changes.

{% hint style="info" %}
**iPad:** tap the gear button on the sequencer toolbar, or use **File > Sequence Settings…**. The tabs are **Info**, **Metadata**, **Media**, **Timings**, **Audio**, **Faces** and **Render**. The differences are given with each section below. There are no data layers on the iPad.
{% endhint %}

![File menu with Sequence Settings selected](<../../../.gitbook/assets/file-menu-sequence-settings.png>)

## Info/Media

The Info/Media tab displays information about the sequence including the xLights release that was used to create the sequence, the number of models saved, the Sequence Type (**Media**, **Animation** or **Effect**) and, if media has been specified, the name and location of the media file.

The sequence type, media file, sequence duration and sequence timing can be changed from this tab after the sequence has been created. Click the button next to **Media** to choose another file. **Hash** identifies the audio file and can't be changed.

![Info / Media tab of a sequence with music](<../../../.gitbook/assets/sequence-settings-info-media.png>)

#### Sequence Duration

Sequence Duration determines the playback length of the sequence in seconds. For Media sequence types this is fixed to the media/audio file length used and cannot be changed. For Animation and Effect sequences it defaults to 30 seconds and can be changed from this window. **Set Default** makes the current length the default for new sequences without music.

#### Sequence Timing

Sequence Timing dictates the playback speed of the sequence. A Sequence Timing of 50 milliseconds would have a playback speed of 20 frames per second. Click **Change...** to change the Sequence Timing. **Set Default** stores the current value as the default. The [new sequence wizard](new-sequence.md) marks it with **Default**, and you can still choose another one there.

$$
fps = 1000ms / sequence timing
$$

When you change it, the sequence is saved, closed and opened again, and the effects move to the nearest frame. With a longer interval, very short effects can be cut off or lost. Press **F10** first to make a backup.

#### Allow Blending Between Models

Allow Blending Between Models determines if effects from the model groups blend with model level effects. If enabled the model groups effect data will be merged with the model effect data. If disabled, models lower in the render order will override effect data of models higher in the render order.

Changes to the length of sequence duration, Sequence Timing, and Allow Blending Between Models require a "Render All" for the change to take effect in the current open sequence.

#### Trimming Audio

You can cut time off the start or the end of the music, or add silence. Enter milliseconds in **Add Before (ms)** and **Add After (ms)**, then click **Adjust Milliseconds**. A positive number adds silence, a negative number cuts: -5000 in **Add After (ms)** removes the last 5 seconds.

xLights doesn't change your audio file. It makes a new one next to it, with both numbers in its name, and then asks you to choose the new media file for your sequence. On a Mac, the new file of an .mp3 is an .m4a.

#### Download Sequence and Lyrics

**Download Sequence and Lyrics** searches online for sequences and lyric timing tracks for the song. It needs a media file. If there are none, xLights says "Nothing available for this song."

#### Overwrite Media Tags

If **Overwrite Media Tags** is ticked, the song, artist and album on the **Meta Data** tab are replaced by the ones in the audio file when you choose another file.

{% hint style="info" %}
**iPad:** the **Info** tab has the duration, **Sequence Type**, **Choose Audio File…** and the option to overwrite the metadata. The frame interval (25, 33, 50 or 100 ms), model blending, render mode and autosave interval are on the **Render** tab. Trimming audio and downloading sequences are not in the iPad's sequence settings.
{% endhint %}

#### Alternate Audio

In addition to the main audio file, a sequence can reference one or more alternate audio tracks, for example only the vocals or only the drums of the same song. Alternate audio can be displayed in the waveform and used by features such as the VU Meter effect and value curves.

Alternate tracks are on the **Audio Tracks** tab. The first row, **Main**, is the sequence's own music. Double-click it to choose another file. If you choose a sequence package (.zip, .piz or .xsqz) there, xLights uses the music in it and also adds its alternate tracks.

| Button | Description |
| --- | --- |
| **Add** | Adds one or more audio files. You can select several at once. |
| **Remove** | Removes the selected track from the sequence. The file stays on the disk. |
| **Change File** | Uses another file for the selected track, for example when it shows "(not found)". |
| **Edit Name** | Changes the name of the track in the lists. |

To see an alternate track, right-click the waveform and choose it under **Audio Track**.

{% hint style="info" %}
**iPad:** the **Audio** tab has the same list, with **Add Track…**, **Rename…**, **Replace File…** and **Remove**.
{% endhint %}

## Metadata

The Metadata tab enables the media metadata to be entered or updated. The attributes supported are the author, email, website, song, artist, album, music url and a comment.

![Meta Data tab with song and artist filled in](<../../../.gitbook/assets/sequence-settings-meta-data.png>)

**Send** starts an email to the address, and **Open** opens the website or music link in your browser.

xLights will read the song, artist and album from the media file. It won't replace information that is already there unless the Overwrite Media Tags setting on the Info / Media tab is ticked.

**Imported From** lists the sequences that effects were imported from, newest first. xLights adds to it when you import effects. **Import > Open Original File** uses this list. Use **Add**, **Remove** and **Change File** to correct it.

Click on **Done** when complete.

## Timings

The Timings tab enables you to create or import one or more sets of timing marks on timing tracks for the audio of your sequence.

![Timings tab with an empty list of timing tracks and the buttons New and Import](<../../../.gitbook/assets/sequence-settings-timings.png>)

This screen is part of the flow when creating a new sequence or can be accessed via this tab at any time after creating a sequence to add additional timing tracks.

Click the name of a track to change it. Click the X button next to a track to delete it with all its marks.

### New

Clicking on **New** opens the **Add Timing Track** window. Choose a **Type**. The window explains the one you selected.

| Type | Description |
| --- | --- |
| **Empty** | A track without marks, to add your own. |
| **25ms**, **50ms**, **100ms** | Marks at a fixed interval. Intervals shorter than the frame interval of the sequence are not listed. |
| **Metronome**, **Metronome w/ Tags** | Marks at an interval you choose, with or without labels. See [Metronome Timing Track](new-sequence.md#metronome-timing-track). |
| **FPP Commands**, **FPP Effects** | Tracks for commands and effects that the Falcon Player runs during the sequence. |
| Audio analysis, such as beats, bars, notes or chords | Marks that are found in the music. These are listed when the sequence has audio and the Vamp plugins are installed. |

If no Vamp plugins are installed, choose **Download Queen Mary Vamp plugins for audio analysis** in the list.

![Add Timing Track window with the Type list open](<../../../.gitbook/assets/sequence-settings-timings-add-track.png>)

{% hint style="info" %}
The audio analysis types use the Vamp plugins to generate the timing marks.
{% endhint %}

Selecting one of the options then presents a window where you can either select the defaults or change the **Track name** or any of the plug-in settings. The settings are different for each type. The picture shows an example.

![Settings window of an audio analysis type with the track name and Beats per Bar](<../../../.gitbook/assets/sequence-settings-timings-vamp-settings.png>)

Click **Generate** and the audio track will be analyzed and a timing track will be created. You can then click New again to select another timing track (‘Beats’) to be created.

![Timings tab with the timing tracks Beats and Bars](<../../../.gitbook/assets/sequence-settings-timings-list.png>)

Click Done when complete.

### Import

The Import button enables you to import timing marks created externally for example using Audacity or where you have created a timing track manually or wish to import one from another sequencer in a supported format.

You will be presented with a window to navigate to and select a file containing the timing marks to import to the timing grid. You can select several files at once. These types can be imported:

| Program | Files |
| --- | --- |
| xLights | .xtiming, .xsq, old .xml sequences |
| Light-O-Rama | .lms, .las |
| Vixen 3 | .tim |
| LSP | .msq |
| Papagayo | .pgo |
| Eleven Labs | .json |
| Subtitles and text (for example from Audacity) | .srt, .txt |

You can repeat this process to import another timing track from the same file or from another file. Click **Done** when complete.

{% hint style="info" %}
**iPad:** use **Add Timing Track…** or import a file. Touch and hold a track to rename, export or delete it. **Export Multiple Tracks…** saves several tracks at once.
{% endhint %}

## Images

The **Media** tab manages the files a sequence uses: images, SVGs, shaders, text files, videos, audio and other files. **Status** shows whether a file is **External** (used from your disk) or **Embedded** (stored inside the .xsq file). Embedding images makes the sequence more portable when shared, but also larger. Files that can't be found are marked "(broken)" or "(not found)". Select a file to see a preview.

| Button | Description |
| --- | --- |
| **Add...** | Adds files to the list. If a file is outside your show and media folders, xLights offers to embed it or to copy it into one of them. |
| **AI Generate...** | Makes a picture with the AI service that you set up in [**Preferences > Services**](settings/services.md). |
| **Rename...** | Changes the name of an embedded image, also in the effects that use it. |
| **Embed**, **Embed All** | Stores the selected file, or all files that can be embedded, inside the sequence. |
| **Extract**, **Extract All** | Saves embedded files to disk and uses them from there. |
| **Remove** | Deletes an embedded file from the sequence. xLights warns you if effects still use it. For external files the button is off. |
| **Check Media...** | Looks for videos and other media in formats that won't work in coming versions of xLights. |

Right-click a file for more. The menu shows only the commands that fit the file:

* **Reload from Disk** and **Re-embed from Disk** read the file again after you changed it in another program.
* **Re-select Image...** chooses another file in place of one that can't be found.
* **Bulk Find Images...** looks in a folder that you choose for all the external images of the sequence, by file name, and uses the ones it finds there. Use it for missing images, or after you copied a show to a new folder.
* **Bulk Copy External Images...** copies images from outside your show and media folders into one of them.

The other kinds of files have the same commands.

{% hint style="info" %}
**iPad:** the **Media** tab has **Add…**, **Bulk Find Missing…**, **Remove Unused Media…**, **Embed All** and **Extract All**. Select a file for the other actions.
{% endhint %}

## Faces

On the **Faces** tab you can make singing faces from pictures that belong to this sequence rather than to a model. The Faces effect can use them on any matrix, and they travel with the sequence when you share it.

1. Click **Add** and enter a name, or click **Import from Model** to copy a face made of pictures from a model in your layout.
2. Double-click a cell in the grid to choose the picture. There is a row for each mouth position, with one column for **Eyes Open** and one for **Eyes Closed**. A missing file is shown in red.
3. Choose the **Image Placement**: **Centered**, **Scaled** (the default), **Scale Keep Aspect Ratio** or **Scale Keep Aspect Ratio Crop**.

**Rename** also updates the Faces effects that use the face. **Download Images** gets ready-made pictures. If a model has a face with the same name, the one from the model is used on that model. See [Singing Faces](../../chapter-four-sequencer/singing-faces/README.md).

{% hint style="info" %}
**iPad:** the **Faces** tab does the same, without **Download Images**.
{% endhint %}

## Data Layers

![Data Layers tab with the Render Mode and the layer tree](<../../../.gitbook/assets/sequence-settings-data-layers.png>)

### Render Mode

If the Render Mode is set to Erase (which is the default value), then the rendered data is erased before every render. If set to **Canvas**, then the rendered data is not cleared before a render, rendering is done over the old data.

{% hint style="info" %}
If set to Canvas mode, deleting an effect will still show when played until it is overridden with a new effect. Imagine a 6 foot painting in which you paint over a 4 foot section. The 2 foot original section is still visible. This is how canvas mode works.
{% endhint %}

{% hint style="info" %}
**iPad:** the render mode is on the **Render** tab. Data layers can't be added or changed on the iPad.
{% endhint %}

### Data Layers

When should you use the data layer to import effects?

Typically if you have sequences from other sequencers such as LOR, Vixen, HLS that you wish to use within xLights. The imported sequence is mapped very efficiently as a data image rather than individual effects. After importing the sequence you can:

* Save it (an .fseq file is created) and run it within xLights or via the Falcon Player
* Add xLights effects to new models via the sequencer
* Selectively override some of the effects from the imported models within xLights.

You cannot however ‘edit’ any of the imported effects directly. In order to do that see the [Import Effects](../import.md) function. When you import a data layer, xLights converts the file from the other sequencer into an \*.iseq file in your show folder. **Render All** then uses that file.

![Render All toolbar icon](<../../../.gitbook/assets/sequence-settings-icon-render-all.png>)

{% hint style="info" %}
The purpose of ‘Render All’ is to render all the effects and data layers without saving to disk. The already imported ISEQ file data is used. If the source (‘LMS’, ‘SEQ’, ‘HLS’ etc) file is changed, then you need to go to the Data Layer tab, click on that layer and select the Re-Import function.
{% endhint %}

### Import

Before using this function, a new sequence should have been created or an existing sequence opened.

![Data Layers tab with only the Nutcracker layer and the Import button marked](<../../../.gitbook/assets/sequence-settings-data-layers-import.png>)

From the File menu, select **Sequence Settings** and then the **Data Layers** tab.

Click on **Import**, navigate to where your input file is, change the file type as required and select the file to be imported. You can import these files: LOR (.lms, .las), HLS (.hlsIdata), Vixen (.vix), Glediator (.gled), Lynx Conductor (.seq) and xLights (.fseq, .iseq).

For a LOR file, the **Import LOR Sequence** window lets you choose whether to turn all channels off at the end, and whether to include channels without effects and channels without a network. For the other sequencers, xLights asks "Turn off all channels at the end?".

On completion of the import, the Data layer details and the number of channels imported to the data layer will be displayed. The file has been imported/converted and stored in an .iseq file.

The normal (and default) option is for the xLights ‘layer’, called **Nutcracker**, to be on the top and the imported sequence data represented below it. When rendered, the data is rendered from the lowest layer upwards, so the xLights effects will be rendered last. (Refer to discussion under Move Up/Move Down).

![Data Layers tab with an imported layer and its source, data file, number of channels and channel offset](<../../../.gitbook/assets/sequence-settings-data-layers-imported.png>)

Click **Channel Offset** to change where the data starts in your channels.

Click **Done**. xLights then renders the whole sequence, after which it can be played.

{% hint style="success" %}
Save the sequence when the render is complete. The imported layer is not kept until you save.
{% endhint %}

{% hint style="success" %}
To view the details of the data that has been imported, double-click on the model's row title to reveal the strands and then the nodes. The imported effects are at the node level.
{% endhint %}

### Delete

Use this function if you wish to delete a data layer that has been created via the import function. Select the layer and click **Delete**.

### Move Up/Move Down

While the most common use of this function is to import effects from a previous sequencer once per sequence, you can import multiple layers to be rendered at the same time. An example of this is where you may have two purchased LOR (or other) sequences for a mega tree singing faces. Or you may have xLights effects on a whole house model which you then want to be ‘overridden’ by the imported data layer.

Using the Up/Down buttons allow you to determine which layer will take precedence over the others. The highest layer will render last i.e. on top of the others and so forth.

### Re-Import

Use this function, if you wish to re-import and overwrite an imported data layer. Normally required if the source, i.e. the LOR sequence, has been amended in any way and you wish to overwrite the previous import without affecting any other effects that may have been added to the sequence within xLights. Select the data layer and click on **Re-Import**, after which, functionality is the same as the Import function.
