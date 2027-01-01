# Guitar

![Icon](<../../.gitbook/assets/effect-guitar-icon.png>)

![Sequencer Grid](<../../.gitbook/assets/effect-guitar-grid.png>)

![Guitar settings with a timing track selected in Track](<../../.gitbook/assets/effect-guitar-settings.png>)

The Guitar effect shows the strings of a guitar, bass guitar, banjo or violin and lights them as the notes play. It reads the notes from the labels of a timing track and works out which string and fret to use for each note.

Each string uses its own color from the palette. If there are fewer colors than strings, the colors start again from the first one.

| **Options/Setting** | **Description** |
| --- | --- |
| **Type** | The instrument: **Guitar** (default, 6 strings), **Bass Guitar** (4 strings), **Banjo** (5 strings) or **Violin** (4 strings). It determines the tuning used to find the string and fret for each note. |
| **Track** | The timing track with the notes. See [Notes in the timing track](guitar.md#notes-in-the-timing-track). |
| **String Appearance** | How the playing strings are drawn. **On** (default) lights a solid band for each string; **Wave** draws a wave like a vibrating string. |
| **Fret Count** | The number of frets on the neck of the instrument (8 to 30, default 19). The higher the fret of a note, the shorter its string is drawn. |
| **Base Wavelength** | The length of the waves (0.1 to 10.0, default 1.0). Higher values produce longer, smoother waves. Only used with **Wave**. |
| **Vary Wavelength By String** | How much the wavelength varies between strings (0.0 to 10.0, default 0.0). Higher values give the lower strings longer waves than the higher strings. Only used with **Wave**. |
| **Fade** | When enabled, each note fades out while it plays. Off by default. |
| **Collapse** | When enabled, the height of each string shrinks while the note plays, like a vibration that dies away. Off by default. |
| **Show Strings** | When enabled, a thin line is drawn for every string that is not playing, and for the rest of a playing string beyond the fret. Off by default. |
| **Vary Wavelength By Fret** | When enabled (default), higher frets have shorter, tighter waves. Only used with **Wave**. |

## Notes in the timing track

The easiest way to get the notes is to import them from a MIDI or music XML file, see [Import Notes](../../chapters/chapter-four-sequencer/timing-tracks.md#import-notes). You can also type them as the labels of the timing marks in any timing track, except a lyric track with phrases, words and phonemes.

A label can hold one or more notes, separated by a space, comma, colon or semicolon. Upper and lower case are the same.

| Label | Meaning |
| --- | --- |
| `E2`, `A#3`, `Bb3` | A note, with # for sharp or b for flat, and its octave. Without a number, octave 4 is used. |
| `40` | A note as a MIDI note number. |
| `S1P3` | A string and a fret: string 1, fret 3. String 1 is the highest string, fret 0 is the open string. |
| `CA`, `CAm`, `CA7` | A chord: the letter C followed by the name of the chord. These are A major, A minor and A7. **Guitar** knows all major, minor and 7 chords, **Bass Guitar** only those without a sharp or flat, **Banjo** only some, and **Violin** none. |

{% hint style="info" %}
Check Sequence reports an error if no timing track is selected, or if there are no notes in it.
{% endhint %}
