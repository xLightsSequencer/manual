# Sequencing on the iPad

This page covers what is different when you sequence by touch. What the effects, layers and timing tracks do is the same as on the desktop. See [Sequencer](../chapter-four-sequencer/README.md).

## Start a New Sequence

Tap **+** on the sequence list.

![The New Sequence sheet with the musical type chosen](<../../.gitbook/assets/ipad-new-sequence.png>)

1. Choose the type.
   * **Musical sequence**: a sequence for a song. The length comes from the music.
   * **Animation**: a sequence without music.
   * **Effect sequence**: a short overlay, without music, to play over other sequences.

   Then tap **Next**.
2. For **Musical sequence**, tap **Browse...** and choose the music file. If it is outside the show folder, the app offers to copy it into your show or media folder. Do that, so that your other devices can find it.
3. For the other types, set **Duration (seconds)**. It starts at 30 and can be up to 3600, which is one hour.
4. Choose the **Frame rate**: **20 fps (50 ms)** is the normal choice, **40 fps (25 ms)** gives smoother movement, and **Custom** takes a **Frame interval (ms)** from 10 to 1000.
5. Tap **Next**, then **Save...**, choose a place inside the show folder, and save.

You can change the frame interval later in **Sequence Settings**.

## The Sequencer Screen

The toolbar has these buttons, from left to right.

| Button                        | What it does                                                                                                              |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| X                             | Closes the sequence. If you have changes, it asks what to do with them.                                                   |
| Save                          | Saves. Touch and hold for **Save As...**. An orange dot means you have unsaved changes. A lock means the file is read-only. |
| Gear                          | Opens **Sequence Settings**                                                                                               |
| Playback buttons and slider   | Rewind, back 10 seconds, stop, play or pause, forward 10 seconds, replay section, and the position in the song            |
| Light bulb                    | **Output to Lights**. Yellow when it is on. See [Play to Your Lights](controllers-and-playback.md#play-to-your-lights).   |
| Palette                       | **Render All**. It shows the percentage while it renders. Touch and hold to see the progress.                             |
| Undo and redo                 | Undo and redo your last changes                                                                                           |
| Inspector and preview buttons | Show or hide the inspector and the previews                                                                               |
| Magnifying glasses            | Zoom the timeline out and in                                                                                              |
| Speaker                       | Volume                                                                                                                    |

**Model Preview** is on the left above the grid and **House Preview** is on the right. When the app window is narrow, a switch lets you see one at a time, and the inspector opens as a sheet.

Drag the divider bars to resize the previews, the inspector and the column of row names. **View > Reset Pane Sizes** puts the previews and the inspector back to their normal size.

### Use Separate Windows

The previews and the inspector tabs can have their own windows, for example on an external display.

* **View > Detach House Preview** and **View > Detach Model Preview** move a preview out.
* **View > Open Effect in New Window** does the same for an inspector tab. **Colors**, **Blending** and **Buffer** have their own commands.
* **Dock Here** in the empty space, or **View > Dock All Windows**, brings them back.

## Add an Effect

![The grid with an effect icon highlighted in the strip at the bottom, ready to be placed](<../../.gitbook/assets/ipad-grid-effect-armed.png>)

1. Tap an effect in the strip at the bottom. It is highlighted, which means it is ready to place.
2. Tap an empty spot in the grid. The effect fills the space between two marks of the active timing track. Without an active timing track it is 1 second long.
3. Tap more spots to place it again. Tap the highlighted icon to stop.

To set the length yourself, drag across the empty space instead of tapping. Without an active timing track, double-tap to fill all the space up to the effects on either side.

Tap the dice to have a random effect made ready to place.

You can also drag a picture, a video or another supported file from Files or Photos onto a model row. The app adds the matching effect and copies the file into the show folder.

## Move, Stretch and Select

| To do this                       | Do this                                                                                   |
| -------------------------------- | ----------------------------------------------------------------------------------------- |
| Select an effect                 | Tap it                                                                                    |
| Move an effect                   | Select it, then drag the middle. You can drag it to another row.                          |
| Change its length                | Select it, then drag an end                                                               |
| Fade in or out                   | Select it, then drag from an end along the top edge                                       |
| Change the kind of fade          | Touch and hold the diamond of the fade                                                    |
| Select several effects           | Hold two fingers still on the grid for a moment, then drag a box                          |
| Select several with a keyboard   | **Cmd** and tap adds or removes one. **Shift** and tap selects up to there.               |
| Clear the selection              | Tap an empty spot with no effect ready to place                                           |

Effects snap to timing marks while you drag. Turn that off with **Snap to Timing Marks** in the **View:** button.

## Gestures

| Gesture on the iPad                                       | What it does                                          | On the desktop                                   |
| --------------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------ |
| Tap an effect                                             | Selects it                                            | Click                                            |
| Tap an effect icon, then tap the grid                     | Adds the effect                                       | Drag the icon to the grid                        |
| Double-tap an empty spot, with an effect ready to place   | Adds the effect. Without an active timing track, it fills the gap. | No match. A double-click opens the effect wheel. |
| Drag the end of an effect                                 | Changes its length                                    | Drag the end                                     |
| Drag an empty spot                                        | Scrolls. With an effect ready to place, it draws one. | Drag selects a box of effects                    |
| Hold two fingers, then drag                               | Selects a box of effects                              | Drag on an empty spot                            |
| Pinch                                                     | Zooms the timeline                                    | **Ctrl** and mouse wheel                         |
| Touch and hold                                            | Opens the menu                                        | Right-click                                      |
| Tap the timeline or the waveform                          | Moves the play marker                                 | Click                                            |
| Drag the timeline                                         | Scrubs through the song                               | No match                                         |
| Drag the waveform                                         | Scrolls                                               | Drag selects a section                           |
| Drag two fingers on the timeline, or touch and hold and then drag | Selects a section to loop                     | Drag on the waveform                             |
| Double-tap a timing mark                                  | Plays that mark over and over                         | Double-click                                     |
| Double-tap a model name                                   | Opens or closes its strands or submodels              | Double-click                                     |
| Touch and hold a model name, then drag it                 | Changes the order of the rows                         | Drag the name                                    |

With an Apple Pencil, double-tap or squeeze the pencil to undo.

## Touch and Hold Menus

Touch and hold something to see what you can do with it. This replaces the right-click.

### Effect Menu

![The menu that opens when you touch and hold an effect](<../../.gitbook/assets/ipad-effect-menu.png>)

The menu of an effect has **Play Effect**, **Copy**, **Cut**, **Edit Timing...**, **Lock**, **Disable**, **Randomize Settings**, **Reset to Defaults**, **Convert To...**, **Edit Description...**, presets and, at the bottom, **Delete**. It can also select every effect in the same row, model or column, and **Create Timing From Effect(s)** makes a timing track from all the effects of the model. **Paste Here** is in the menu after you copy an effect.

For [effect symbols](../chapter-four-sequencer/effect-symbols.md), the menu has **Create Symbol from Effect...**. It also has **Link to Symbol...** when the sequence has a symbol, and **Unlink from Symbol** when the effect is linked to one. **Tools > Effect Symbols...** lists the symbols in the sequence.

With several effects selected, it has the commands that work on all of them. You can align their starts, ends or centers, match their length, close the gaps between them, or snap them to the closest timing mark.

On an empty spot, the menu has **Paste Here** after you copy an effect. If you selected a box, it also has **Create Random Effects** and **Clear Selected Range**.

### Edit Menu

The **Edit** menu in the menu bar also has **Color Replace...**, **Shift Effects...**, **Shift Effects And Timing...**, **Shift Selected Effects...**, **Effect Presets...** and **Command Palette...**. **Find / Replace...** searches the labels of timing marks, such as the words of the lyrics, and not the effects. See [Edit on the iPad](../chapter-five-menus/edit.md#edit-on-the-ipad).

### Row Name Menu

Touch and hold a name at the left of the grid.

* On a model you can copy, cut, paste and delete its effects, add and delete layers, show strands, submodels and nodes, turn rendering on or off, play only that model, and export it as an .fseq, a video or a GIF.
* On a timing track you can rename or delete it, break down phrases and words, import lyrics, export it, split or halve its marks, and create song regions.

### The View Button

The button above the row names shows **View:** and the name of the current view. Tap it to:

* Switch to another view
* Add or import a timing track, and show or hide all timing tracks
* Zoom to fit, or to the selection
* Open or collapse all models and layers
* Set, go to and delete tags
* Change how the grid looks and behaves

These settings in the menu change how the grid works.

| Setting                         | Starts as    |
| ------------------------------- | ------------ |
| **Snap to Timing Marks**        | On           |
| **Timing Play on Double-Tap**   | On           |
| **Paste Mode**                  | **By Cell**  |
| **Effect Backgrounds**          | On           |
| **Transition Marks**            | On           |
| **Alternate Timing Format**     | Off          |
| **Hide Color Update Warning**   | Off          |
| **Grid Spacing**                | **Medium**   |

## Timeline, Waveform and Loops

* Tap the timeline or the waveform to move the play marker. The red line of the marker shows while the song plays or is paused.
* To loop a section, drag two fingers across the timeline. Then touch and hold the colored band and choose **Play Loop Region**, **Render Loop Region** or **Clear Loop**.
* Touch and hold the waveform to change what it shows: the full range, bass, treble, alto, vocals or a custom band. You can also show it as a spectrogram, or mark the onsets. If the song has regions, touch and hold a part of the waveform that is outside them.

### Stems

The iPad can split the song into drums, bass, vocals and everything else, and show or play only one of them. Touch and hold the waveform and choose one of the **Stem** entries.

The first time, the app asks to install the stem model. This is a download of about 65 MB that uses about 180 MB of storage. It needs Wi-Fi once. After that it works without a connection.

### Song Regions

Song regions divide the song into parts such as verse and chorus. Touch and hold a region to edit it, to copy its effects to another region, or to export it as a sequence. Drag the boundary between two regions to move it. See [Song Structure Regions](../chapter-four-sequencer/song-structure-regions.md).

## Timing Tracks

Tap the **View:** button and choose **Add Timing Track...**. You can choose from:

* **Empty**
* Fixed intervals of 25, 50 or 100 ms, or your own
* **Metronome...**
* **Audio Onsets**, **Audio Tempo** or **Audio Chords**, found in the music
* **AI Lyrics from Audio**, if a speech service is on
* **Search Lyrics Online (LRCLIB)**
* **Import Notes (MIDI / MusicXML / Audacity)...**

Tap the circle next to the name of a timing track to make it the active one. New effects then use its marks.

![The menu that opens when you touch and hold a timing mark](<../../.gitbook/assets/ipad-timing-row-menu.png>)

| To do this                | Do this                                                                                     |
| ------------------------- | ------------------------------------------------------------------------------------------- |
| Add a mark                | Touch and hold an empty spot and choose **Add Mark Here**, or press **T** while it plays    |
| Split a mark              | With the play marker inside it, touch and hold it and choose **Split at Play Marker**, or press **S** |
| Name a mark               | Touch and hold it and choose **Rename Mark**                                                |
| Join two marks            | Touch and hold the first and choose **Merge with Next**                                     |
| Move a mark or its edge   | Drag it                                                                                     |
| Hear a mark               | Double-tap it                                                                               |

### Lyrics

Touch and hold the name of a timing track.

* **Import Lyrics...** adds text that you type or paste.
* **Speech to Lyrics...** listens to the song and writes the words. You see it only when the sequence has music and a speech service is on in **Tools > AI Services...**. With Apple Intelligence the music stays on the iPad. Other services upload it.
* **Breakdown Phrases** splits phrases into words, and **Breakdown Words** splits words into phonemes for singing faces.

Add words that the app does not know in **Tools > User Lyric Dictionary...**. See [Singing Faces](../chapter-four-sequencer/singing-faces/README.md).

## Change Effect Settings

![The inspector with the Colors tab open for the selected effect](<../../.gitbook/assets/ipad-inspector-colors.png>)

Select an effect. The inspector has four tabs, shown as icons.

| Tab          | Same as this desktop window                                                                         |
| ------------ | --------------------------------------------------------------------------------------------------- |
| **Effect**   | **Effect Settings**                                                                                 |
| **Colors**   | [**Colors**](../chapter-four-sequencer/changing-an-effect/changing-color-settings.md)               |
| **Blending** | [**Layer Blending**](../chapter-four-sequencer/layers/layer-blending.md)                            |
| **Buffer**   | [**Layer Settings**](../chapter-four-sequencer/layers/layer-settings.md)                            |

When several effects are selected, the inspector shows how many. What you change applies only to the effect that is shown. To copy it to the others:

* **One setting**: touch and hold the setting and choose **Apply to ... Other Selected**. The menu shows the number of effects.
* **Everything**: tap the button with the four arrows at the top of the inspector. It copies every setting and color of the shown effect to the others. Settings that belong to one kind of effect go only to effects of that kind.

The menu on the **Colors** tab saves and loads palettes, and has **Update Palette** and **Update Only Colors** to copy the colors to the other selected effects.

### Presets

Choose **Edit > Effect Presets...**, or touch and hold an effect and choose **Manage Presets...**, to open your [presets](../chapter-four-sequencer/effect-presets.md). To save one, touch and hold an effect and choose **Save as Preset...**. To use one on an effect you already have, touch and hold the effect and choose it from the menu.

## Sequence Settings

Tap the gear, or choose **File > Sequence Settings...**.

| Tab          | What is on it                                                                                       |
| ------------ | --------------------------------------------------------------------------------------------------- |
| **Info**     | Audio file, sequence type and length                                                                |
| **Metadata** | Song, artist and similar details                                                                    |
| **Media**    | The files that the sequence uses, and any that are missing                                          |
| **Timings**  | Import and export of timing tracks                                                                  |
| **Audio**    | Other versions of the song, such as an instrumental                                                 |
| **Faces**    | Picture sets for singing faces on a matrix                                                          |
| **Render**   | Render mode, model blending, frame interval and autosave                                            |

**Timings** imports xLights .xtiming, LOR .lms and .las, Papagayo .pgo, .srt, Audacity .txt, ElevenLabs .json, Vixen 3 .tim, LSP .msq, and timing tracks from another .xsq.

{% hint style="info" %}
Changing the frame interval saves, closes and opens the sequence again.
{% endhint %}

If the sequence has files that cannot be found, a banner says so. Tap **Review** to fix them.

## Display Elements

**View > Edit Display Elements...** chooses which models and timing tracks are in each view, and their order. You can make, rename, copy and delete views here, and hide or remove models that have no effects. See [Views](../chapter-four-sequencer/views.md).

## Import Effects

**Tools > Import Effects...** copies effects from another sequence into the open one.

![The Import Effects screen after Auto Map, with the Candy Canes model mapped to Candy Canes in the source sequence](<../../.gitbook/assets/ipad-import-effects.png>)

1. Tap **Choose Source Sequence...** and pick the file.
2. Tap **Auto Map** to match the names it knows.
3. For the rest, tap a source model, tap the model you want it on, and tap **Map →**.
4. Tap **Timing** to choose which timing tracks to bring in.
5. Tap **Apply**.

If both shows have moving heads and the source moves them with DMX effects, the app asks **Convert the DMX moves to Moving Head effects?** when you open the file. Tap **Convert...**, or **Skip**. See [Moving Heads](../chapter-five-menus/import.md#moving-heads).

The whole import is one undo step.

| Type of file     | File names                             |
| ---------------- | -------------------------------------- |
| xLights          | .xsq, .xsqz, .zip and .piz packages    |
| LOR              | .loredit, .lms, .las, .lpe             |
| SuperStar        | .sup                                   |
| HLS              | .hlsIdata                              |
| Vixen            | .vix, .tim                             |

Save the mapping with **Save Hints...** if you will import from the same source again, and use **Load Hints...** the next time. If you do not see these buttons, tap **More**. The iPad uses .xmaphint files. It cannot load the .xmap and .xjmap mapping files from the desktop.

## Export and Share

| To get                              | Do this                                                                                                                                                           |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A video of the house preview        | **Tools > Export House Preview...**. Choose the size and the quality. It makes an .mp4 file.                                                                      |
| One model as a video, GIF or .fseq  | Touch and hold the model name                                                                                                                                     |
| The music                           | **Tools > Export Audio...**. It exports what the waveform shows, so you can export one stem.                                                                      |
| The whole sequence for someone else | **Tools > Package Sequence...**. It makes an .xsqz file with the layout and media that the sequence needs. You can leave out the audio or the videos.             |
| A list of effects                   | **Tools > Export Effects...**. It makes a .csv file.                                                                                                              |

Only share music that you have the right to share.

Run **Tools > Check Sequence...** before you render the final version. It lists problems such as missing files.

## Keyboard Shortcuts

These work with any keyboard connected to the iPad. **Help > Key Bindings...** shows more of them. You cannot change them on the iPad.

| Keys                                  | What they do                                                  |
| ------------------------------------- | ------------------------------------------------------------- |
| **Space**                             | Play or pause                                                 |
| **Shift+Space**                       | Replay the section                                            |
| **Home**, **End**                     | Go to the start or the end                                    |
| **,** and **.**                       | Back or forward one frame                                     |
| **Cmd+S**, **Cmd+Shift+S**            | Save, save as                                                 |
| **Cmd+W**                             | Close the sequence                                            |
| **Cmd+Z**, **Cmd+Shift+Z**            | Undo, redo                                                    |
| **Cmd+C**, **Cmd+X**, **Cmd+V**       | Copy, cut, paste                                              |
| **Cmd+D**                             | Duplicate                                                     |
| **Cmd+A**, **Esc**                    | Select all, clear the selection                               |
| **Cmd+F**                             | Find and replace text in timing marks                         |
| **Cmd+Shift+P**, **Cmd+Shift+K**      | Effect presets, command palette                               |
| **Cmd+R**                             | Render all                                                    |
| **Cmd+=**, **Cmd+-**                  | Zoom the timeline in, out                                     |
| **Cmd+1**, **Cmd+2**                  | Show or hide the preview, the inspector                       |
| **T**, **S**                          | Add a timing mark, split a timing mark at the play marker     |
| **L**, **U**                          | Lock, unlock the effect                                       |
| Arrow keys                            | Select the next effect in that direction                      |
| **Option+Left**, **Option+Right**     | Move the effect one frame                                     |
| **Shift+Left**, **Shift+Right**       | Move the end of the effect one frame                          |
| **Option+Up**, **Option+Down**        | Move the effect up or down a layer                            |
| **Shift+I**, **Shift+A**              | Insert a layer above, below                                   |
| **Cmd+Shift+D**                       | Display elements                                              |
