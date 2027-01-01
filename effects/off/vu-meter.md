# VU Meter

## VU Meter

![Icon](<../../.gitbook/assets/image (399).png>)

![Sequencer Grid](<../../.gitbook/assets/image (681).png>)

![VU Meter effect settings](<../../.gitbook/assets/effect-vu-meter-settings.png>)

The VU Meter effect reacts to the music. Depending on the type, it follows the sound level, the notes in the music, or the marks of a timing track.

Settings that the selected type does not use are grayed out.

| Option/Settings | Description |
| --- | --- |
| **Bars** | <p>The number of bars (1 to 100, default 6). Some types use it for something else:</p><p>For the pulse and jump types, it is the number of frames that it takes to fade out or fall back.</p><p>For the timed sweep and chase types, it is the width of the bar in pixels.</p><p>For <strong>Level Shape</strong>, a higher number gives a star or snowflake more points.</p><p>Except for the <strong>Timing Event Pulse</strong> and <strong>Timing Event Jump</strong> types, xLights uses no more than the width of the model in pixels.</p> |
| **Type** | What the effect shows (default **Waveform**). See [Types](vu-meter.md#types). |
| **Timing Track** | The timing track to follow. Only for the **Timing Event** types and **Pulse**. The **Timing Event** types need a track with one row, so their list leaves out lyric tracks that are broken down into words. **Pulse** can use any track. |
| **Filter Label** | Only reacts to timing marks whose label has this word. It must be the whole word, with the same capital letters. To react to several labels, type them with a semicolon between them, such as `kick;snare`. Then the whole label must be the same as one of them. Leave it empty to react to all marks. Not used by **Pulse**. |
| **Regex** | Treats the filter as a regular expression, a pattern language for text. |
| **Sensitivity** | <p>How loud the music must be before the effect reacts (0 to 100, default 70). Some types use it for something else:</p><p>For <strong>Level Shape</strong>, it is the size of the shape.</p><p>For <strong>Spectrogram Peak</strong>, it is how long the peak lines stay up.</p><p>For <strong>Spectrogram Line</strong> and <strong>Spectrogram Circle Line</strong>, it is how many earlier lines stay visible while they fade.</p><p>For <strong>Timing Event Color</strong>, it is the brightness where there is no matching timing mark.</p> |
| **Gain** | Makes the effect react as if the music is louder or, with a negative number, softer (-100 to 100, default 0). Has a value curve. |
| **Shape** | <p>The shape for <strong>Level Shape</strong>: Circle, Square, Diamond, Star, Tree, Crucifix, Present or Heart, each also filled, and Candy Cane, Snowflake or SVG.</p> |
| **SVG File** | The picture to use when **Shape** is **SVG**. |
| **Slow Down Falls** | Lets the bars or the shape shrink slowly after a loud moment, instead of jumping back. On at the start. For the **Spectrogram** types and **Level Shape**. |
| **Start Note**, **End Note** | The range of notes that the effect listens to (0 to 127, default 36 to 84). Notes outside this range are ignored. Use it to follow only the low or only the high notes of a song. These are MIDI numbers, and 60 is Middle C. |
| **Logarithmic X axis** | Spaces the bars so that the low notes take less room. Only for the **Spectrogram** types. |
| **Horizontal Offset** | Moves the effect sideways (-100 to 100, default 0). For **Level Shape** and **Spectrogram Circle Line**. Leave it at 0 for the other **Spectrogram** types, because any other number makes each bar only one pixel wide. Has a value curve, but only for **Level Shape** and **Spectrogram Circle Line**. |
| **Vertical Offset** | Moves the effect up or down (-100 to 100, default 0). For **Spectrogram Circle Line**, **Waveform**, **Frame Waveform** and **Level Shape**. Has a value curve. |
| **Audio Track** | Which music to listen to: **Main** or another track of the sequence, for example only the drums. See [Alternate Audio](../../chapters/chapter-five-menus/file/sequence-settings.md#alternate-audio). |

{% hint style="info" %}
**iPad:** The **Timing Track** list is empty, so you can't choose a track there. Choose it on a computer. The iPad then uses it.
{% endhint %}

## Types

### The Notes and the Level of the Music

| Type | What it shows |
| --- | --- |
| **Spectrogram** | A bar for each group of notes, from low on the left to high on the right. The height is how loud the notes are. The colors blend from bottom to top. |
| **Spectrogram Peak** | The same, with a line on top of each bar that shows the last peak. The line has the last color of the palette. |
| **Spectrogram Line** | The same as a line instead of bars. |
| **Spectrogram Circle Line** | The same as a line that goes around in a circle. |
| **Volume Bars** | The level of the last moments, as bars that scroll across the model. |
| **Waveform** | The waveform of the last moments, scrolling across the model. |
| **Frame Waveform** | The waveform of the current frame only, as a line. |
| **On** | Lights the whole model. The brightness follows the level. |
| **Color On** | Lights the whole model. The level chooses the color from the palette. |
| **Dominant Frequency Colour** | Lights the whole model. The strongest note between **Start Note** and **End Note** chooses the color from the palette. The model is dark when no note is louder than **Sensitivity**. |
| **Dominant Frequency Colour Gradient** | The same, but blends between the colors. |
| **Intensity Wave** | Vertical bars that scroll across the model. With one color, the brightness of each bar follows the level. With more colors, the level chooses the color. |

### When the Music Is Louder than Sensitivity

| Type | What it shows |
| --- | --- |
| **Level Bar** | One vertical bar. In every frame above **Sensitivity**, it moves to the next place and gets the next color. |
| **Level Random Bar** | The same, but the bar jumps to a random place. |
| **Level Color** | Lights the whole model and changes to the next color. |
| **Level Pulse** | Lights the whole model and fades out. |
| **Level Pulse Color** | The same, with the next color for each pulse. |
| **Level Jump** | A bar from the bottom that jumps to the level of the music and falls back. |
| **Level Jump 100** | The same, but always jumps to the full height. |
| **Level Shape** | A shape in the middle of the model. Its size follows the level. |

### On a Timing Mark

| Type | What it shows |
| --- | --- |
| **Pulse** | Lights the whole model at each mark and fades out. |
| **Timing Event Pulse** | The same, and can use **Filter Label**. |
| **Timing Event Pulse Color** | The same, with the next color at each mark. |
| **Timing Event Color** | Lights the whole model and changes to the next color at each mark. |
| **Timing Event Jump** | A bar from the bottom that jumps to the level of the music at each mark and falls back. |
| **Timing Event Jump 100** | The same, but always jumps to the full height. |
| **Timing Event Bar** | One vertical bar that moves to the next place and gets the next color at each mark. |
| **Timing Event Bar Bounce** | The same, but the bar turns around at the edges of the model. |
| **Timing Event Random Bar** | The same, but the bar jumps to a random place. |
| **Timing Event Bars** | Bars that fill the model. Their colors shift at each mark. |
| **Timing Event Spike** | A bar in one color sweeps across the model after each mark. |
| **Timing Event Sweep** | A bar sweeps across the model after each mark. The colors blend from bottom to top. |
| **Timing Event Sweep 2** | The same, but the colors blend across the width of the bar. |
| **Timing Event Timed Sweep** | A bar crosses the model in exactly the length of the mark, and moves out past both edges. |
| **Timing Event Timed Sweep 2** | The same, but the bar stays inside the edges. |
| **Timing Event Alternate Timed Sweep** | Like **Timing Event Timed Sweep**, but the direction changes at each mark. |
| **Timing Event Alternate Timed Sweep 2** | Like **Timing Event Timed Sweep 2**, but the direction changes at each mark. |
| **Timing Event Timed Chase From Middle** | Two bars move from the middle to the edges in the length of the mark. |
| **Timing Event Timed Chase To Middle** | Two bars start at the edges, move inward and pass each other in the length of the mark. |

### When a Note Is Played

These types only listen to the notes between **Start Note** and **End Note**. Except for **Note On**, they react when those notes are louder than **Sensitivity**.

| Type | What it shows |
| --- | --- |
| **Note On** | Lights the whole model. The brightness follows how loud the notes are. |
| **Note Level Pulse** | Lights the whole model and fades out. |
| **Note Level Jump** | A bar from the bottom that jumps to the level of the notes and falls back. |
| **Note Level Jump 100** | The same, but always jumps to the full height. |
| **Note Level Bar** | One vertical bar that moves to the next place and gets the next color. |
| **Note Level Random Bar** | The same, but the bar jumps to a random place. |
