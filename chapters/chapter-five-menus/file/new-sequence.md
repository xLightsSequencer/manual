# New Sequence

To create a new sequence, either use the New Sequence icon, select **New Sequence** from the File menu or press **Ctrl+N** (**Cmd+N** on a Mac). The following screen is displayed:

![First page of the new sequence wizard, What kind of sequence?, with the buttons Musical sequence, Animation and Effect sequence](<../../../.gitbook/assets/new-sequence-wizard.png>)

Each page of the wizard has one main button. Press **Enter** to choose it.

{% hint style="info" %}
If you do change your mind about creating a sequence, click on the **Don't Create Sequence** button or press **Esc**.
{% endhint %}

{% hint style="info" %}
**iPad:** the steps are different. See [New sequence on the iPad](#new-sequence-on-the-ipad).
{% endhint %}

### Musical Sequence

If creating a music sequence, click on **Musical sequence**. A **Choose Audio file** window will open, defaulting to your media directory.

You can select one of these types to filter which files can then be selected:

| Type | Files |
| --- | --- |
| **FPP Audio Files** | \*.mp3, \*.ogg, \*.m4p, \*.mp4, \*.m4a, \*.aac, \*.wav, \*.flac, \*.wma, \*.au, \*.mkv, \*.mov |
| **xLights Audio Files** | \*.mp3, \*.ogg, \*.m4p, \*.mp4, \*.avi, \*.wma, \*.au, \*.wav, \*.m4a, \*.mid, \*.mkv, \*.mov, \*.mpg, \*.asf, \*.flv, \*.mpeg, \*.wmv, \*.flac |
| **xLights Sequence Package** | \*.zip, \*.piz, \*.xsqz. xLights takes the music out of the package and copies it to the ImportedMedia folder in your show folder, together with any alternate audio tracks. |

If in doubt, select FPP Audio Files.

{% hint style="danger" %}
The most common supported files on the FPP are .mp3 and .ogg. There is limited support for .mp4 and .m4p files for audio. Constant Bit Rate (CBR) audio works well. Variable Bit Rate (VBR) is quite uncommon.
{% endhint %}

The next page is **Frame rate**. Select the frames per second (fps) for your sequence.

![Frame rate page with the buttons 40 fps (25 ms), 20 fps (50 ms) and Custom...](<../../../.gitbook/assets/new-sequence-frame-rate.png>)

| Button | Description |
| --- | --- |
| **40 fps (25 ms)** | Movement is smoother, but the files are larger. |
| **20 fps (50 ms)** | Good for most sequences. This is the most common one. |
| **Custom...** | Opens the **Frame Interval** window, where you type a **Frame interval (ms)** from 10 to 1000. The window shows how many frames per second that is. |

The button with the **Default** mark is your default frame rate, and **Enter** chooses it. At first this is 20 fps. To use another default, click **Set Default** beside **Sequence Timing** in [Sequence Settings](sequence-settings.md#sequence-timing). If your default is not 20 or 40 fps, **Custom...** has the mark.

The line below the buttons says what you get if you click **Done** at the bottom of the window now, for example 20 fps and all models. Use it if you are in a hurry and don't need the other pages. If something is wrong, for example because the audio file could not be read, the line says what to do, and **Done** is off until it is fixed.

On the **Timings** tab you can select one or more of a number of timing options, which will generate timing marks automatically (similar to those that can be done via Audacity).

After the frame rate comes the **View** page. The view sets which models the new sequence starts with. Choose it in the **Start with:** list and then press **Quick Start**. Besides your own views you can choose **All Models**, or **Empty** to start without any models. The view that is selected at first is set with **Default View** in [**Preferences > Sequences**](settings/sequences.md).

![View page with the Start with list, the Quick Start button and the More Options button](<../../../.gitbook/assets/new-sequence-select-view.png>)

The next screen displayed will be the sequencer grid and all the models from the selected View will be displayed.

If you selected **More Options** instead, then you are presented with the **Import data** page.

![Import data page with a button for each program and the Skip button](<../../../.gitbook/assets/new-sequence-import-data.png>)

Use it to bring in a sequence from Light-O-Rama, HLS, Vixen, Glediator or Lynx, or a rendered xLights sequence, as a data layer. See [Data Layers](sequence-settings.md#data-layers).

If you don't want to import anything, press **Skip**. The **Other tasks** page is displayed:

![Other tasks page with the buttons Edit Metadata, Import Timings and Done](<../../../.gitbook/assets/new-sequence-optional-tasks.png>)

**Edit Metadata** and **Import Timings** go to the **Meta Data** and **Timings** tabs of the same window. You can also click on any of the tabs for the corresponding functionality. See [Sequence Settings](sequence-settings.md). You can do all of this later too, for example import timing marks by right-clicking a timing track in the sequencer.

Click on **Done** when complete.

At this stage a new empty sequence has been created. You can...

* Select Save to save the sequence in your show folder – you will be prompted for a sequence name.
* Click on the Sequencer tab and continue with
  * Adding models for this sequence to the sequencer view,
  * Creating/adding timing marks
  * Dropping effects on the sequencer grid
  * Playing the sequence

{% hint style="success" %}
Ensure that you save the sequence prior to exiting to save the work that has been done so far. By default though, the sequence changes are saved every 3 minutes to a backup file next to the sequence, ‘xxx.xbkp’ (where xxx is the name of the sequence). A sequence that was never saved is backed up as ‘\_\_.xbkp’ in your show folder. See [Backup and Recovery](backup-and-recovery.md).
{% endhint %}

### Animation Sequence

If creating an animation sequence, click on **Animation**. No media/audio file is required or requested for.

The next page first asks for the **Duration (seconds)**. It starts at 30 seconds, or at the length that you stored with **Set Default** in [Sequence Settings](sequence-settings.md#sequence-duration). Use a point for decimals, such as 45.5. xLights asks you to confirm a sequence longer than an hour. Choose the frame rate on the same page. The other steps are the same as for a musical sequence.

![Frame rate page of an animation, with the Duration (seconds) field above the frame rate buttons](<../../../.gitbook/assets/new-sequence-frame-rate-animation.png>)

The new sequence wizard adds a default timing track for you, called New Timing, so the sequence has somewhere to place timing marks from the start.

### Effect Sequence

If creating an effect sequence, click on **Effect sequence**. An Effect Sequence is a special sequence type designed for reusable effect overlays that won't interfere with other models on your controllers. Effect sequences are saved as sparse V2 FSEQ files containing only the channel ranges used. This makes them well suited to short, reusable effects that can be layered on top of other sequences.

The next page asks for the **Duration (seconds)** and the frame rate, as for an animation. After you choose the frame rate, the sequence is created straight away, without a view. The **Display Elements** window opens so that you can add only the models that the effect needs.

### Metronome Timing Track

This option enables you to create a timing track with marks at fixed intervals of your choice, e.g. every 1 second or every 5 seconds. This is especially useful for animation sequences so that you don’t then have to go through and create timing marks manually.

![Timings tab with the Add Timing Track window open and Metronome chosen as the type](<../../../.gitbook/assets/new-sequence-metronome-type.png>)

Click on the **Timings** tab, click **New** and then select **Metronome** as the **Type**.

In the popup window select the timing interval between each mark in milliseconds, i.e. 1000 for every 1 second, 5000 for every 5 seconds.

![Metronome timing window with 5000 milliseconds](<../../../.gitbook/assets/new-sequence-metronome-interval.png>)

The interval must be a multiple of the frame interval that you selected earlier (i.e. 50 milliseconds if 20fps was selected). If it isn't, xLights rounds it and tells you. Then give the track a name.

**Metronome w/ Tags** also puts a label on each mark, and can vary the interval:

| Option | Description |
| --- | --- |
| **Interval (ms)** | The time between two marks. |
| **Vary the interval at random** | Makes the time between marks different each time. **Shortest interval (ms)** sets the lower limit. |
| **Number the marks from 1 to** | Labels the marks 1, 2, 3 and so on, up to this number, then starts again at 1 (default 4). |
| **Or use these words** | Labels the marks with your own words instead of numbers. Put a comma between the words. |
| **Use the labels in random order** | Picks the labels at random. |

Click on **Done** when complete. xLights will create a timing track with timing marks at the specified intervals.

The subsequent process is the same as in the Musical Sequence. By default, xLights will create an animated sequence that is 30 seconds in length. To change this, type another length on the page with the frame rate. For a sequence that is already created, click on **File > Sequence Settings** and change the **Sequence Duration (seconds)**. Click **Set Default** next to it to use that length for new animations and effect sequences.

![File menu with Sequence Settings selected](<../../../.gitbook/assets/file-menu-sequence-settings.png>)

![Info / Media tab of an animation with Sequence Duration (seconds) marked](<../../../.gitbook/assets/sequence-settings-duration.png>)

### New sequence on the iPad

1. In the sequence list, tap **+**.
2. Under **Type**, tap **Musical sequence**, **Animation** or **Effect sequence**, and tap **Next**.
3. Under **Content**, for a musical sequence, tap **Browse…** and choose the music file. Copy it into the show folder when asked, so that the sequence can find it on your other devices. For an animation or effect sequence, set the **Duration (seconds)** (30 at first).
4. On the same page, choose the frame rate: **40 fps (25 ms)**, **20 fps (50 ms)** or **Custom**. **20 fps (50 ms)** is already chosen and has the **Default** mark. With **Custom** you set a **Frame interval (ms)** from 10 to 1000. Tap **Next**.
5. Under **Save**, check the summary, tap **Save…**, and choose the name and the place for the sequence.

You can change the frame interval later on the **Render** tab of the [Sequence Settings](sequence-settings.md). The iPad does not store a default frame rate or duration of your own.

There are no steps to choose a view, import data or add timing tracks. Add the models and timing tracks in the sequencer afterward. See [Sequencing on the iPad](../../chapter-seven-ipad/sequencing.md).
