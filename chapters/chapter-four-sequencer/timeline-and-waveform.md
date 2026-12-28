# Timeline and Waveform

## Timeline and Waveform

The top section of the display window is the Timeline section and indicates the scale that the waveform and sequencer is displaying.

![Timeline ruler showing the first seconds of a song](<../../.gitbook/assets/sequencer-ruler.png>)

Drag along the timeline to select a section, which is marked with arrows. It plays once, and the section you have highlighted on the waveform stays as it is. When it has played, the arrows disappear and the waveform highlight is there to be played again.

![Section selected on the timeline with arrows, above a shorter highlighted section on the waveform](<../../.gitbook/assets/sequencer-ruler-selection.png>)

The waveform shows the audio of the media file that belongs to the sequence.

![Audio waveform of a song](<../../.gitbook/assets/sequencer-waveform.png>)

### Clicking on the timeline and waveform

On the desktop, **Playhead Mode** decides what a click does. Set it in [Preferences > Effects Grid](../chapter-five-menus/file/settings/effects-grid.md).

| Playhead Mode | Click on the timeline | Click on the waveform |
| --- | --- | --- |
| **Click Plays** (default) | Plays from there | Sets the start position, without playing |
| **Click Moves Playhead** | Moves the playhead there and shows that frame. Playback pauses. | The same as on the timeline |

{% hint style="info" %}
**iPad:** a tap on the timeline or the waveform moves the play head. Drag along the timeline to scrub. To mark a section that repeats, drag with two fingers, or touch and hold and then drag, on the timeline. Touch and hold the section for **Play Loop Region**, **Render Loop Region** and **Clear Loop**.
{% endhint %}

### Zoom in and Zoom out

You can control how much of the song you see.

![Zoom In and Zoom Out buttons](<../../.gitbook/assets/sequencer-zoom-buttons.png>)

{% tabs %}
{% tab title="Windows" %}
* Double-click the waveform to zoom in. Hold **Shift** or **Ctrl** and double-click to zoom out.
* Hold **Ctrl** and turn the mouse wheel over the grid or the waveform.
* Press **+** or **-**, or click **Zoom In** or **Zoom Out** on the View toolbar.
* Right-click the timeline and choose **Reset Zoom** to see the whole song, or **Zoom to Selection** when a section is highlighted.
{% endtab %}

{% tab title="Mac" %}
* Double-click the waveform to zoom in. Hold **Shift** or **Cmd** and double-click to zoom out.
* Hold **Cmd** and scroll over the grid or the waveform. On a trackpad you can also pinch over the grid.
* Press **+** or **-**, or click **Zoom In** or **Zoom Out** on the View toolbar.
* Right-click the timeline and choose **Reset Zoom** to see the whole song, or **Zoom to Selection** when a section is highlighted.
{% endtab %}

{% tab title="iPad" %}
* Pinch the grid.
* Tap the zoom buttons in the toolbar, or press **Cmd+=** and **Cmd+-**.
* The View menu above the row names has **Zoom to Fit** and **Zoom to Selection**.
{% endtab %}

{% tab title="Linux" %}
The same as on Windows.
{% endtab %}
{% endtabs %}

When a sequence is opened, the timeline is automatically fitted so that the full sequence fits the width of the sequencer viewport.

The timeline can be zoomed out far enough to show effects that lie beyond the end of the sequence duration, so any effects left past the end of a shortened sequence stay visible and reachable.

By default, zooming keeps the play marker in view. To zoom around the mouse pointer instead, set **Timeline Zooming** to **Mouse Marker Position** in [Preferences > View](../chapter-five-menus/file/settings/view.md).

{% hint style="info" %}
**iPad:** **Zoom To Play Marker**, in the View menu of the menu bar, does the same. It is on by default. When it is off, zooming keeps the left edge of the timeline in place.
{% endhint %}

![Timeline zoomed in, with the time counter, the start marker and the play marker](<../../.gitbook/assets/sequencer-zoomed-in.png>)

### Scroll Left/Right

Hold **Shift** and turn the mouse wheel over the waveform or the grid to move both left or right. The scroll bar below the grid does the same. On the iPad, swipe left or right.

![Timeline, waveform and grid scrolled to a later part of the song](<../../.gitbook/assets/sequencer-scrolled.png>)

### Playing

When playing the sequence, a vertical line indicates the start position, and another vertical line, right through the grid, shows the position of the audio that is playing.

The time counter displays the current position from the beginning of the sequence. While a range is highlighted on the waveform, **Selected** shows how long it is.

![Time and length of the highlighted range below the View list](../../.gitbook/assets/sequencer-time-fps.png)

You can highlight a range on the waveform to play only that section. If you move your cursor on the waveform towards either edge of the highlighted area, a hand appears and you can use that to move the edge.

* **Play** starts at the start position, or plays the highlighted section.
* **Pause** stops for a moment. Click **Pause** again to go on from the same place. If you click **Play** instead, playing starts again from the start position.
* **Stop** ends playing and goes back to where it started.
* **First Frame** and **Last Frame** go to the beginning or the end of the sequence. They don't start playing.
* **Replay Section** plays the highlighted section over and over.

![Replay Section button](<../../.gitbook/assets/sequencer-replay-section-button.png>)

{% hint style="info" %}
**iPad:** stop goes back to the beginning of the sequence. The replay button works when an effect or a timing mark is selected.
{% endhint %}

These keys work on the desktop with the default [shortcuts](shortcuts.md). On a Mac, use **Cmd** or **Control** where the table says **Ctrl**.

| Key | What it does |
| --- | --- |
| **Space** | Plays or stops. When paused, it goes on playing. |
| **Pause** | Pauses |
| **Home**, **End** | Goes to the start or the end of the song |
| **,** and **.** | Goes back or forward one frame |
| **Ctrl+.** | Remembers the current place |
| **Ctrl+/** | Goes back to the remembered place |
| **Ctrl+0** to **Ctrl+9** | Scrolls the timeline to a [tag](#timeline-tags) |
| **Ctrl+Shift+0** to **Ctrl+Shift+9** | Scrolls the timeline to 0%, 10%, up to 90% of the sequence |

Clicking on an effect in the grid does not change the highlighted section of the waveform. The effect becomes the focus point if you zoom in and out, but the play range stays the same.

What a double-click does is set by **Double Click Mode** in [Preferences > Effects Grid](../chapter-five-menus/file/settings/effects-grid.md):

* **Play Timing** (default): double-click an effect or a timing mark to highlight its range on the waveform and play it. Hold **Shift** and double-click a timing mark to edit its label.
* **Edit Text**: double-click a timing mark to edit its label. Hold **Shift** and double-click an effect or a timing mark to highlight its range on the waveform. A double-click does not play in this mode.

Double-click an empty part of a timing track to move the start position there. In an empty part of the grid, a double-click opens the [effect wheel](adding-an-effect.md#radial-effect-wheel).

### Time Display Format

The timeline can show time either as minutes, seconds and milliseconds or as seconds and milliseconds only. Tick **Show Alternate Timing Format** in [Preferences > Effects Grid](../chapter-five-menus/file/settings/effects-grid.md) for the second one. On the iPad, choose **Alternate Timing Format** in the View menu above the row names.

### Audio Scrubbing

Hold **Ctrl** (**Cmd** on a Mac), press the left mouse button on the waveform and drag. On the iPad, drag along the timeline.

![Line on the waveform while scrubbing, at the edge of a highlighted section](../../.gitbook/assets/sequencer-audio-scrub.png)

The audio will be played as you scrub the line. Therefore you can play a small section again and again, backwards and forwards, to find a particular note, timing mark or word of a lyric.

### Timeline Menu

Right-click the timeline for this menu:

![Menu of the timeline with zoom, tags and song structure](<../../.gitbook/assets/sequencer-ruler-menu.png>)

* **Zoom to Selection** and **Reset Zoom**
* **0** to **9** and **Delete**, for [Timeline Tags](#timeline-tags)
* **Add Song Structure Boundary Here** and the other items for [Song Structure Regions](song-structure-regions.md)

You can also hold **Alt** (**Option** on a Mac) and click the timeline to add a song structure boundary, and drag a boundary to move it.

### Waveform Display Options

Right-click the waveform (touch and hold it on the iPad) for other ways to look at the audio. They can make timing work easier on different kinds of music.

| Menu item | What it shows |
| --- | --- |
| **Render Selected Region** | Renders the highlighted section, also when **Suspend Render** is on |
| **Raw waveform** | The full audio |
| **Bass waveform**, **Treble waveform**, **Alto waveform** | Only the low, high or middle notes |
| **Custom filtered waveform** | Only the range of notes that you enter |
| **Non Vocals waveform**, **Vocals waveform (center extract)** | The music without the voice, or mostly the voice. This works for songs with the voice in the center of the stereo sound. |
| **Perceptual (LUFS)** | How loud the music sounds to the ear |
| **Stem — Drums**, **Bass**, **Other**, **Vocals (ML)** | One part of the song. See [Stems](#stems). |
| **Classify Audio…** (Mac and iPad) | Only the moments in which a sound that you choose, such as an instrument, is heard |
| **Double height waveform** | A waveform twice as high |
| **Show onsets** | Marks where drums and other sharp sounds begin |
| **Show pitch contour** | A colored line that follows the pitch, useful for vocals and melody |
| **View as spectrogram** | The strength of low to high notes in place of the waveform |
| **Audio Track** | Another audio track of the sequence, if it has more than one. Playing goes on from the same place. |

What you hear follows the filter that you pick. If you choose the vocals stem, for example, you can listen to just the singing while you set timing marks. Choose **Raw waveform** to go back.

To make room for more rows, tick **Small Waveform** in [Preferences > Effects Grid](../chapter-five-menus/file/settings/effects-grid.md).

{% hint style="info" %}
**iPad:** some names differ. The full audio is called **Full Range** and the custom filter **Custom Band…**. **Double Waveform Height** is in the View menu above the row names.
{% endhint %}

### Stems

The stem items split the song into drums, bass, vocals and everything else, on your own device. The first time, xLights asks where to install the model it needs: in the show folder or in a media folder. It is stored there in a folder named `ai-models`.

{% tabs %}
{% tab title="Windows" %}
The download for the four stems is about 300 MB. **Stem — Guitar** and **Stem — Piano** use a second model of about 250 MB. They replace the stems you already have, and guitar and piano are then no longer part of **Other**. xLights asks before it does this.

If the stem items aren't in the menu, your copy of xLights was built without them.
{% endtab %}

{% tab title="Mac" %}
Needs macOS 12 or later. The download is about 65 MB and takes about 180 MB on disk. There are four stems, without guitar and piano.
{% endtab %}

{% tab title="iPad" %}
The download is about 65 MB, takes about 180 MB of storage and needs Wi-Fi. There are four stems, without guitar and piano.
{% endtab %}

{% tab title="Linux" %}
The same as on Windows.
{% endtab %}
{% endtabs %}

On the desktop, the stems are saved next to the audio file, for example `My Song_Stem_Drums.m4a`, and added to the sequence as extra audio tracks. See the audio tracks in [Sequence Settings](../chapter-five-menus/file/sequence-settings.md).

### Timeline Tags

![Red Boxes Highlight Timeline Tags](<../../.gitbook/assets/sequencer-timeline-tags.png>)

Timeline Tags allow the user to create "bookmarks" on the timeline, numbered 0-9. Press **Ctrl+0** to **Ctrl+9** (**Cmd** or **Control** on a Mac) to scroll the timeline to a tag. The play marker stays where it is.

To add a tag, right-click on the timeline at the desired location and select a number 0-9. Numbers with check marks already have tags placed on the timeline. You can reuse a number with a check mark, but the previous location will be overwritten.

To delete a tag, right-click the timeline, select **Delete** and then the number of the tag you want to remove. **All** removes every tag.

![Delete submenu with All and the tags in use](<../../.gitbook/assets/sequencer-ruler-menu-delete-tag.png>)

{% hint style="info" %}
**iPad:** use **Set Tag**, **Go To Tag**, **Delete Tag** and **Clear All Tags** in the View menu above the row names. With a keyboard, **Control+Shift+0** to **9** sets a tag at the play head and **Control+0** to **9** moves the play head to it.
{% endhint %}
