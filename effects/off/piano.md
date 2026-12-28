# Piano

![Icon](<../../.gitbook/assets/image (609).png>)

![Sequencer Grid](<../../.gitbook/assets/image (618).png>)

![Settings of the Piano effect](<../../.gitbook/assets/effect-piano-settings.png>)

The Piano effect shows a piano keyboard and presses the keys that a timing track names. The labels of the marks in the track are the notes.

| Option/Setting | Description |
| --- | --- |
| **Type** | How the keys are shown: True Piano (default) or Bars. |
| **Start MIDI Channel [0-127]** | The lowest key to show (default 60). Start and End set the range of the keyboard: the wider the range, the more keys are drawn. 60 is the ‘Middle C’ key on the piano. |
| **End MIDI Channel** | The highest key to show (0 to 127, default 72). |
| **Show Sharps and Flats** | Shows and plays the black keys. On by default. |
| **Fade notes** | Fades a key while its note lasts. Off by default. |
| **Track** | The timing track with the notes. |
| **Vertical Scale** | <p>Height of the keyboard (0 to 100, default 100).</p><p>Has a value curve.</p> |
| **Horizontal Offset** | Moves the keyboard to the side (0 to 100, default 0). |

The colors of the palette are used in this order: white keys, black keys, pressed white keys, pressed black keys, and the lines between the keys.

## Get the notes into a timing track

You can import the notes from a file, or let xLights find them in the audio.

1. Right-click the name of a timing track and choose **Import Notes**.
2. Enter a **Track name**.
3. In **Notes from**, choose **Audacity Timing File**, **Music XML File** or **MIDI File**. If the sequence has audio, you can also choose **Polyphonic Transcription**, which makes xLights find the notes in the song. This takes a while and is not stable: save your sequence first, because xLights can crash.
4. Choose the **File**. Polyphonic Transcription doesn't need one.
5. For a Music XML or MIDI file, choose the **Track in the file**. If the notes don't line up with the song, change **Move start (seconds)** and **Length (%)**.
6. Click **Import**.
7. In the Piano effect, select the new track in **Track**.

More about this is in [Timing Tracks](../../chapters/chapter-four-sequencer/timing-tracks.md#import-notes).

{% hint style="info" %}
**iPad:** Add a timing track and choose **Import Notes (MIDI / MusicXML / Audacity)…** as the type. Polyphonic Transcription isn't on the iPad: do it on the desktop, save, and open the sequence on the iPad afterwards.
{% endhint %}


## Type the notes yourself

You can also use any timing track and change its labels. Select the track in **Track**.

![Timing marks labeled C, D, A and G, and the Track setting of the Piano effect](<../../.gitbook/assets/effect-piano-timing-labels.png>)

Then, expand the view so that you can see the labels of the timing track and change the labels to match the required keys. The label can be the key letter or can be the MIDI value of the key.

You can also specify multiple values in one label and accordingly multiple keys will be depressed.

![A timing mark labeled A B G, and the model preview with three keys down](<../../.gitbook/assets/effect-piano-multiple-notes.png>)

You can use a value of C# to depress the C# key, C to depress the C key or multiple values such as C F A to depress three keys.

Multiple key formats are supported:

* 0-127: MIDI codes
* C4 or C#4: note and octave (C4 is Middle C, 60)
* C or C#: notes (assumed to be 4th octave)
* Bb or Bb4: a flat instead of a sharp

Capital or small letters both work. Keys are separated by a space, comma, colon or semicolon.

{% hint style="success" %}
**Tools > Check Sequence** tells you when a Piano effect uses a timing track that is missing or that has no notes.
{% endhint %}
