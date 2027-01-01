# Music

![Icon](<../../.gitbook/assets/image (685).png>)

![Sequencer Grid](<../../.gitbook/assets/image (137).png>)

![Settings of the Music effect](<../../.gitbook/assets/effect-music-settings.png>)

The Music effect, called **Music Effect** in xLights, analyzes the audio of the sequence and shows how strong each range of notes is. The sequence needs audio. Select at least two colors.

| Option/Settings | Description |
| --- | --- |
| **Bars** | Number of bars to show (1 to 100, default 20). The range of notes also has an influence on it. |
| **Type** | <p>Morph (default) - starts at the bottom and goes to the top. (Use layer settings to change/rotate direction).</p><p>Bounce - Similar to Morph, but bounces after each completion.</p><p>Collide - Color bars start at the outside and move inwards.</p><p>Separate - Color bars start in the middle and separate out.</p><p>On - The whole bar comes on for as long as the note lasts. With <strong>Fade</strong>, it fades away.</p> |
| **Start Note**, **End Note** | The range of notes (MIDI values) that the effect uses (0 to 127, default 60 and 80). Notes outside this range are ignored. Value 60 is ‘Middle C’. |
| **Sensitivity** | How loud a note must be to start the effect (0 to 100, default 50). The effect lasts as long as the note is above this level. A higher value needs louder music, so you see less. |
| **Offset** | <p>Moves the left edge of the effect to the right, in pixels (0 to 100, default 0). With Scale Bars, the bars fill the width that is left.</p><p>Has a value curve.</p> |
| **Scale Bars** | Spreads the bars across the whole width of the model. When it is off, each bar is one pixel wide. |
| **Notes Scaling** | <p>Makes the effect react more in quiet parts of the song.</p><ul><li>None (default): Notes aren’t scaled.</li><li>Individual Notes: Each note is scaled such that every note will reach 100% at some time during the effect.</li><li>All Notes: Notes are scaled such that one note will reach 100% at some time during the effect.</li></ul> |
| **Color** | <p>How the colors are used: Distinct (default), Blend or Cycle.</p><p>With Cycle, a note uses the first color of the palette the first time it plays, the second color the next time, and so on.</p> |
| **Fade** | Morph and Bounce: each bar is bright at its front and gets more transparent toward its tail. The other types change from bright to transparent, or the other way round, while the note lasts. Off by default. |
| **Logarithmic X axis** | Puts more of the low notes together in one bar, so that they take less room and the high notes get more. Use it when the bars at the low end move all the time and the rest hardly at all. |
