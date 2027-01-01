# Creating a New Sequence

## Creating a New Sequence

{% hint style="info" %}
**iPad:** The iPad has its own, shorter steps. See [On the iPad](#on-the-ipad) at the end of this page.
{% endhint %}

Click on the **New Sequence** icon, or press **Ctrl+N** (**Cmd+N** on a Mac)

![The main toolbar with the New Sequence button highlighted](<../../../.gitbook/assets/quickstart-toolbar-new-sequence.png>)

and from the following screen, select **Musical sequence**.

![The first page of the wizard with Musical sequence, Animation and Effect sequence](<../../../.gitbook/assets/quickstart-new-sequence-type.png>)

* **Musical sequence** follows a song.
* **Animation** has no music. You choose how long it is.
* **Effect sequence** is an overlay to play over other sequences.

Select the media file for the audio.

![The Choose Audio file window with a song selected](<../../../.gitbook/assets/base64ea12587e51658d98.png>)

Under **Frame rate**, select the frames per second (FPS). **20 fps (50 ms)** is good for most sequences. **40 fps (25 ms)** looks smoother but makes larger files. With **Custom...** you type another frame interval, from 10 to 1000 ms. The button marked **Default** is the normal choice.

For an animation or an effect sequence there is no song to select. This page then also asks for the **Duration (seconds)**. An effect sequence is created as soon as you choose the frame rate.

{% hint style="success" %}
In a hurry? From this page on, you can click **Done** at the bottom of the window to create the sequence right away. The page says which frame rate and models it will use.
{% endhint %}

On the next page, **View**, choose which models go into the sequence under **Start with:**. Leave it at **All Models** to get everything in your layout. With **Empty** you add the models later.

You can now click on **Quick Start** and create timing marks later, or you can create timing marks now by clicking on the **Timings** tab.

![The wizard page View with Quick Start, More Options and the Timings tab highlighted](<../../../.gitbook/assets/quickstart-new-sequence-select-view.png>)

{% hint style="info" %}
**More Options** can import data from another sequencer, such as LOR, Vixen or HLS, fill in details about the song, and add timing tracks. You can skip it.
{% endhint %}

If you forget to do it at this stage and move on to the next screen, you can always create timing marks later: right click the name of a timing track in the sequencer and choose **Add Timing Track**, or use the **Timings** tab in **File > Sequence Settings**. A sequence without a timing track gets an empty one called 'New Timing'.

Click on **New** to create a new timing track.

![The Timings tab with the New button highlighted](<../../../.gitbook/assets/quickstart-new-sequence-timings-tab.png>)

The **Add Timing Track** window opens. If the Queen Mary Vamp plugins have not been installed, then the **Type** list has only the built-in types and an entry to download the plugins. In which case select **50ms** and continue. You can add new or additional timing tracks at any time later.

![The Add Timing Track window with the Type list open, without the Vamp plugins](<../../../.gitbook/assets/quickstart-timing-add-without-vamp.png>)

{% hint style="success" %}
You don't need the plugins to find the beat. Once the sequence is open, right click a timing track, choose **Add Timing Track** and select **Audio Tempo**. It puts a mark on every beat in the music.
{% endhint %}

To get the plugins, select **Download Queen Mary Vamp plugins for audio analysis** in the list and click **OK**. After installing them, close xLights and open it again.

If the Queen Mary Vamp plugins have been (correctly) installed, then the list has a number of additional types.

Select **Bar and Beat Tracker: Beats** in the **Type** list. (You can select any one, but this is one of the common timing marks used). Then click **OK**.

A window with the settings of the plugin opens. Leave the default values and click **Generate**. The picture shows a sample plugin; the title and the settings in your window are those of the plugin you chose.

![The settings window of a sample timing plugin with the Generate button highlighted](<../../../.gitbook/assets/quickstart-timing-vamp-bar-beat-tracker.png>)

You can click on **New** again to add an additional timing track if you wish, or click on **Done** to move on to the next step.

![The Timings tab with the track Beats and the Done button highlighted](<../../../.gitbook/assets/quickstart-new-sequence-timings-done.png>)

(This example clicks on **Done**).

xLights creates the sequence and opens the **Sequencer** tab.

### On the iPad

1. On the **Sequences** screen, tap **+**.
2. Under **Type**, choose **Musical sequence**, **Animation** or **Effect sequence**, and tap **Next**.
3. Under **Content**, tap **Browse…** and pick the song. For an animation or effect sequence, set the **Duration (seconds)** instead, up to 3600 (one hour). Then choose the **Frame rate**: **40 fps (25 ms)**, **20 fps (50 ms)** or **Custom** (10 to 1000 ms). Tap **Next**.
4. Under **Save**, tap **Save…** and choose the name and the place in your show folder. The sequence is saved right away.

The iPad does not ask for a view or timing marks. Add timing tracks when the sequence is open. The iPad does not use Vamp plugins, but it has the built-in types, such as **Audio Tempo**, **Audio Onsets** and **Audio Chords**.
