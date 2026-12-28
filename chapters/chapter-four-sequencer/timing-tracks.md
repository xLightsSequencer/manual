# Timing Tracks

## Timing Tracks

xLights can support multiple timing tracks on the sequencer, each with different frequencies of timing marks. If a new sequence has no timing track, xLights creates an empty one called ‘New Timing’ for it. Timing tracks can be added with **File > Sequence Settings**, on the **Timings** tab.

![File menu with Sequence Settings highlighted](<../../.gitbook/assets/file-menu-sequence-settings.png>)

![Sequence Settings window on the Timings tab, with a list of timing tracks and the New and Import buttons](<../../.gitbook/assets/sequence-settings-timings-list.png>)

{% hint style="info" %}
**iPad:** Open **File > Sequence Settings…** and choose **Timings**. **Add Timing Track…** makes a new track, and you can rename, delete, export and import tracks in the same place. You can also touch and hold the name of a timing track in the sequencer to get a menu for that track. See [Sequencing on the iPad](../chapter-seven-ipad/sequencing.md).
{% endhint %}

Click **New** to open the **Add Timing Track** window. Choose a **Type** from the list. A short description appears for the one you select.

You can also right click the name of a timing track in the sequencer and select **Add Timing Track**. That list has four more types that listen to the music. They are marked in the table.

![Add Timing Track window with the Type list open](<../../.gitbook/assets/sequence-settings-timings-add-track.png>)

| Type | What you get |
| --- | --- |
| **Empty** | A track without marks. Add the marks yourself. |
| **25ms**, **50ms**, **100ms** | A mark at this fixed interval from start to end. |
| **Metronome** | A mark at an interval you type in, in milliseconds. |
| **Metronome w/ Tags** | The same, with a number or a word on each mark. See [Metronome with Tags](timing-tracks.md#metronome-with-tags). |
| **FPP Commands** | A track where each label is the name of a command preset that Falcon Player (FPP) runs at that mark. |
| **FPP Effects** | A track where each label is the name of an effect that FPP runs at that mark. |
| **Audio Onsets**, **Audio Tempo**, **Audio Chords** | Only in the right click menu. Marks made from the audio of the sequence. See [Audio-Generated Timing Tracks](timing-tracks.md#audio-generated-timing-tracks). |
| **AI Lyrics from Audio** | Only in the right click menu. The words of the song, found by a speech-to-text service. |
| Vamp plugins | The remaining entries come from the Vamp audio analysis plugins, for example for bars and beats. |

25ms is in the list only when the sequence runs at 40 frames per second or faster, and 50ms only at 20 frames per second or faster. The audio entries need a sequence with audio.

If no Vamp plugins are installed, the list ends with **Download Queen Mary Vamp plugins for audio analysis**. Choose it to get them. The Microsoft Store version of xLights downloads and installs them for you. Other versions open the download in your web browser, and you install the plugins yourself. Then close and reopen xLights.

{% hint style="info" %}
**iPad:** There are no Vamp plugins on the iPad. The list has **Empty**, **Fixed 25 ms**, **Fixed 50 ms**, **Fixed 100 ms**, **Fixed (custom interval)…**, **Metronome…**, **FPP Commands**, **FPP Effects**, the audio types, **AI Lyrics from Audio**, **Search Lyrics Online (LRCLIB)** and **Import Notes (MIDI / MusicXML / Audacity)…**.
{% endhint %}

You can also import a timing track that has been created externally. Click the **Import** button instead of the **New** button. The **Choose Timing file(s)** window opens, where you can browse for the timing file. Set the file type to match your file, select it and click **Open**. The new timing track can be a lyric track with phrases and words broken down into phonemes. The file types are listed under [Importing Timing Track](timing-tracks.md#importing-timing-track).

![Choose Timing file(s) window](<../../.gitbook/assets/base6428a098d66b2ad664.png>)

{% hint style="info" %}
If you are trying to import a LOR timing grid and it is not retrieved i.e. the window is empty, use any xml supported editor and check the LMS xml file for a section called \<timingGrids>. The section should contain a subsection called \<timingGrid> which must contain an attribute called "type=freeform".
{% endhint %}

When you create a timing track it is added to the [view](views.md) you are in and to the Master View. To have your timing tracks in every view, right click a timing track name and select **Add Timing Tracks to All Views**. Timing tracks are local to a sequence.

{% hint style="info" %}
**iPad:** A new timing track is added to all views.
{% endhint %}

{% hint style="info" %}
The timing marks create a grid but once the effects are dropped they have no relation to the original timing marks that were used to drop them. You can switch to any other timing track and have a completely different grid.
{% endhint %}

If you have multiple timing tracks defined,

* Each timing track has a different color of timing marks.
* You can select the timing track radio button (to the left of the timing track name) to show the marks of that track in the grid. You can switch on more than one timing track at the same time. The topmost track that is switched on is the active one: effects snap to its marks.
* You can rename a timing track by right clicking on the timing track name, selecting **Rename Timing Track** and typing a new name.
* You can hide them while you work in the Master View: right click a timing track name and select **Hide All Timing Tracks**. **Show All Timing Tracks** brings them back.

![Three timing tracks in different colors, with their marks and the radio button beside each name](<../../.gitbook/assets/sequencer-timing-track-colors.png>)

You can set up timing marks on any timing track manually. Make the timing track active, play the sequence and press the **t** key each time you want a timing mark to appear. This is equivalent to what is called a 'tapper' function. Pressing **t** inside an existing mark splits that mark, and **s** also splits the mark at the play position. If you drag a time range first, **t** adds a mark that covers the range.

You can also have xLights create fixed timing interval timing tracks by selecting **Metronome** as the type. xLights asks for the interval in milliseconds and then for a name. The interval is rounded to a whole number of frames.

### Metronome with Tags

**Metronome w/ Tags** makes a metronome track with a label on each mark. The labels are handy for counting beats, or for effects that read the text of a timing track.

| Option | Description |
| --- | --- |
| **Interval (ms)** | Time between marks. Starts at ten frames. |
| **Vary the interval at random** | Gives each mark a random length between the shortest interval and the interval. |
| **Shortest interval (ms)** | Shortest random length (default 50). |
| **Number the marks from 1 to** | Counts from 1 to this number and starts again (default 4). |
| **Or use these words** | Type your own labels, separated by commas. They repeat until the end of the sequence. |
| **Use the labels in random order** | Picks the labels at random instead of in order. |

{% hint style="info" %}
**iPad:** Choose **Metronome…** and switch on the options for a random interval or for tags.
{% endhint %}

### Audio-Generated Timing Tracks

xLights can also analyze the audio of the sequence and make the timing marks for you. Right click the name of a timing track, select **Add Timing Track** and choose one of these types:

* **Audio Tempo** detects the beat, shows you the tempo it found and creates a track with a mark on every beat.
* **Audio Onsets** places marks at detected percussive onsets.
* **Audio Chords** detects the chords being played, shows you the key it found and creates a timing track whose back-to-back marks are labeled with the chord names.
* **AI Lyrics from Audio** creates a timing track with the words that are sung or spoken in the audio. It is in the list only when a speech-to-text service is set up in [**File > Preferences > Services**](../chapter-five-menus/file/settings/services.md). It works best with clean voice tracks. **AI Speech 2 Lyrics** in the right click menu of a timing track does the same. The words are put on a new timing track named AutoGen.

These tracks can be edited straight away.

{% hint style="info" %}
**iPad:** The same four types are available. Set up the speech-to-text service with **Tools > AI Services…**.
{% endhint %}

![Sequencer with timing tracks created by Audio Onsets, Audio Tempo and Audio Chords, with chord names on the marks](<../../.gitbook/assets/sequencer-audio-timing-tracks.png>)

### Fixed Timing Tracks

The 25ms, 50ms, 100ms and Metronome types create a Fixed Timing Track. Fixed Timing Tracks are not editable and the timing marks cannot be changed. Fixed timing tracks are colored orange in the sequencer tab by default.

![A fixed metronome timing track, shown in orange below the other timing tracks](<../../.gitbook/assets/sequencer-fixed-timing-track.png>)

To edit a Fixed timing track the user must right click and select **Make Timing Track Variable** (**Make Variable** on the iPad).

![Timing track right click menu with Make Timing Track Variable highlighted](<../../.gitbook/assets/sequencer-make-timing-track-variable.png>)

### Adding/Removing Timing Track

While on the sequencer tab, you can add new timing tracks or delete an existing timing track at any time.

Right click the name of any timing track and select **Add Timing Track** or **Delete Timing Track**. On the iPad, touch and hold the name.

![Timing track right click menu with Add Timing Track and Delete Timing Track marked](<../../.gitbook/assets/sequencer-timing-menu-add-delete.png>)

### Subdividing and Editing Marks

Right click a timing track name for tools that work on the whole track:

| Menu item | What it does |
| --- | --- |
| **Generate Subdivided Timing Tracks** | Makes new tracks from this one and leaves the original as it is. Under **Split the marks**, choose to cut each mark into 2, 3, 4, 6 or 8 marks. Under **Combine the marks**, choose to join 2, 4 or 8 marks into one. You get one new track for each box you tick. Click **Generate**. |
| **Select Timing Marks** | Selects all the marks of the track. |
| **Copy Row**, **Paste Row** | Copies the marks to another timing track. |
| **Create Song Regions from Timing Track** | Turns the marks into [song structure regions](song-structure-regions.md). |
| **Import Lyrics** | Paste the lyrics, one phrase per line, and set the start and end time. The phrases are spread evenly over that time. This replaces what is on the track. |
| **Breakdown Phrases**, **Breakdown Words** | Splits phrases into words, and words into phonemes for [singing faces](singing-faces/README.md). |
| **Remove Words**, **Remove Phonemes**, **Remove Words and Phonemes** | Takes these layers away again. |

Right click a timing mark in the grid for tools that work on the selected marks:

| Menu item | What it does |
| --- | --- |
| **Divide Timings** | Asks for a number and cuts each selected mark into that many equal parts. Not available on a fixed timing track. |
| **Auto Label Timings** | Numbers the selected marks from **First number** to **Last number** and starts again. |
| **Breakdown Phrase**, **Breakdown Word** | The same as for the whole track, but only for this mark. |
| **Generate AI Image for Phrase...** | On the phrase row. An AI service makes a picture from the words, and xLights adds it as a Pictures effect to the row you choose. You need a service that can make images, see [Services](../chapter-five-menus/file/settings/services.md). |
| **Add "-shimmer"**, **Remove "-shimmer"** | On the phoneme row, adds or removes the ending that makes a singing face shimmer. |
| **Duplicate Selection to Timing Track...** | Copies the selected marks to another timing track. You need at least two tracks. |
| **Find...**, **Find Next**, **Find Previous**, **Replace All...** | Finds or changes the labels on the track, for example to fix a word in imported lyrics. |
| **Lock**, **Unlock** | Protects marks from being moved or deleted by accident. |

Hold **Shift** and double-click between two marks to type or change the label. A plain double-click plays that part of the song. **Double Click Mode** in [Effects Grid preferences](../chapter-five-menus/file/settings/effects-grid.md#double-click-mode) swaps the two. You can also give keys to the divide actions, see [Shortcuts](shortcuts.md#dividing-timings).

{% hint style="info" %}
**iPad:** Touch and hold the track name for **Generate Subdivided Timing Track…**, **Halve Timing Marks**, **Divide Timing Marks…**, **Auto-Label Marks…**, **Select All Marks**, **Breakdown Phrases** and **Breakdown Words**. Touch and hold a mark for **Rename Mark**, **Split at Play Marker**, **Merge with Next**, the breakdown and shimmer items, and **Delete Mark**. Touch and hold an empty place on the track for **Add Mark Here**.
{% endhint %}

### Online Lyric Search

Right click a timing track and select **Search for Lyrics Online...** to look up lyrics by song title and artist. The title and artist are filled in from the sequence settings. Click **Search**, select a result to see the words in the preview, and click **Use Lyrics**. Results marked as synced bring the time of each line with them. Other lyrics are spread evenly over the sequence.

{% hint style="warning" %}
The lyrics replace everything that is on this timing track. Add an empty timing track first if you want to keep what you have. You can undo the change.
{% endhint %}

{% hint style="info" %}
**iPad:** Choose **Search Lyrics Online (LRCLIB)** as the type when you add a timing track.
{% endhint %}

Lyrics can also be generated from the audio with a speech-to-text service, see [Audio-Generated Timing Tracks](timing-tracks.md#audio-generated-timing-tracks).

### Importing Timing Track

You can also import timing marks created externally (the most common being those created via Audacity or another xLights sequence).

![Timing track right click menu with Import Timing Track marked](<../../.gitbook/assets/sequencer-timing-menu-import.png>)

This capability includes importing a Singing Face (xLights Papagayo) timing track.

{% hint style="success" %}
If you wish to select and delete multiple timing marks all at once, uncheck the circle beside the timing track and then drag select with the yellow dashed rectangle and hit the delete key.
{% endhint %}

In order to import a timing track, right click a timing track name, then select **Import Timing Track**. Choose the file type at the bottom of the window, select one or more files of that type and click **Open**. The last imported track becomes the active one.

| File type | Made by |
| --- | --- |
| .xtiming | xLights, with Export Timing Track |
| .xsq, .xml | Another xLights sequence. You choose which of its timing tracks to import. |
| .pgo | Papagayo |
| .srt | Subtitle files |
| .txt | Audacity labels |
| .tim | Vixen 3 |
| .lms, .las | LOR |
| .msq | LSP |
| .json | Eleven Labs |

{% hint style="info" %}
**iPad:** Import from the **Timings** page of **File > Sequence Settings…**. Choose the format first and then the file. The iPad reads the same formats, except the old xLights .xml sequences.
{% endhint %}

The timing tracks from the specified file are imported as xLights timing tracks - the following is an example of one that has been imported from LSP.

![Timing tracks in the sequencer after an import](<../../.gitbook/assets/sequencer-imported-timing-tracks.png>)

Importing of a PGO timing track is covered in [Singing Faces](singing-faces/README.md#importing-papagayo-files).

### Exporting Timing Track

Similarly to export a timing track, right click on the timing track name, select **Export Timing Track**, and save it as an .xtiming file.

![Right click menu of a lyric timing track with Export Timing Track marked](<../../.gitbook/assets/sequencer-timing-menu-export.png>)

This capability includes exporting a singing face (xLights Papagayo) timing track.

You can export the file as a PGO file, if you wish to provide the file for use in another type of sequencer (LOR). This file type is offered only for a track with phrases, words and phonemes. If you wish to use the track in another xLights sequence, then export it as an .xtiming file.

![Save window with the Timing files and Papagayo files types in the list](<../../.gitbook/assets/base642497528acc874de2.png>)

Multiple timing tracks can be exported to a single .xtiming file by selecting them in the **Export Timing Tracks** window.

![Export Timing Tracks window with a check box for each timing track](<../../.gitbook/assets/sequencer-select-timings.png>)

{% hint style="info" %}
**iPad:** Touch and hold the track name and choose **Export Timing Track…** or **Export as Papagayo (.pgo)…**. To put several tracks in one .xtiming file, use the **Timings** page of **File > Sequence Settings…**.
{% endhint %}

{% hint style="success" %}
Timings are created just like effects which means they have a duration. Every timing effect has a starting edge and an ending edge. So you can have a timing effect that goes from 1 to 2 seconds and then another from 3 to 4 seconds with nothing in between 2 and 3 seconds. If you want one in there just select a range and hit "t" then drag the edges over to connect to the existing timing effects.
{% endhint %}

## Import Notes

The purpose of this function is to create a timing track by importing the notes from an external source such as a MIDI file, from an externally generated source such as Audacity or from a music XML file.

Right click on the timing track name and select **Import Notes**.

![Timing track right click menu with Import Notes highlighted](<../../.gitbook/assets/sequencer-timing-menu-import-notes.png>)

Fill in the window and click **Import**. The timing track is then created from the notes.

![Import Notes window with the track name, the source of the notes and the file](<../../.gitbook/assets/sequencer-import-notes.png>)

| Option | Description |
| --- | --- |
| **Track name** | Name for the new timing track (default Notes). |
| **Notes from** | **Audacity Timing File**, **Music XML File**, **MIDI File** or **Polyphonic Transcription**. |
| **File** | Click **Choose...** and select the file with the notes. |
| **Track in the file** | Which track to use. Only for MIDI and music XML files. |
| **Move start (seconds)** | Moves all notes earlier or later (-10 to 10). Only for MIDI and music XML files. |
| **Length (%)** | Stretches or shrinks the notes to fit your audio (1 to 200, default 100). 200 makes them take twice as long. Only for MIDI and music XML files. |

{% hint style="warning" %}
**Polyphonic Transcription** listens to the audio of the sequence instead of reading a file. It is slow and is known to be unstable, so save your sequence first.
{% endhint %}

{% hint style="info" %}
**iPad:** Choose **Import Notes (MIDI / MusicXML / Audacity)…** as the type when you add a timing track. Polyphonic Transcription is not on the iPad.
{% endhint %}

Once the timing track has been created, it can be edited or adjusted if required.

Then, when using the [Piano effect](../../effects/off/piano.md), select this timing track as its **Track**.
