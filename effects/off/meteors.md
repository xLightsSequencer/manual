# Meteors

![Icon](<../../.gitbook/assets/image (482).png>)

![Sequencer Grid](<../../.gitbook/assets/image (966).png>)

![Meteors settings with the default values](<../../.gitbook/assets/effect-meteors-settings.png>)

The Meteors effect generates a number of meteor like streaks of color.

| Option/Settings | Description |
| --- | --- |
| **Colors** | <p>Defines the colors of the meteors:</p><ul><li><strong>Rainbow</strong> (default) uses random colors, not the ones you selected.</li><li><strong>Range</strong> uses random colors between the first two colors selected in the Colors window.</li><li><strong>Palette</strong> gives each meteor one of the colors selected in the Colors window, at random.</li></ul> |
| **Effect** | Selects the direction of the meteors: **Down** (default), **Up**, **Left**, **Right**, **Implode** (toward the center), **Explode** (away from the center), **Icicles** (dripping streaks of different lengths) or **Icicles + bkg** (the same, with dim icicles in the background). |
| **Count** | Controls how many meteors there are (1 to 100, default 10). The larger the model, the more meteors you get for the same value. Has a value curve. |
| **Trail Length** | Controls the length of the tail of the meteor (1 to 100, default 25). Has a value curve. |
| **Swirl Intensity** | Controls whether the meteors move in a straight line (0, default) or swirl from side to side (up to 20). It does nothing for **Implode** and **Explode**. Has a value curve. |
| **Speed** | Controls the speed of the meteor effect (0 to 50, default 10). Has a value curve. |
| **Warm up frames** | Runs the effect for this number of frames before it starts, so that there are already meteors on the model in the first frame (0 to 100, default 0). |
| **Horizontal Offset** | Moves the center of the effect to the left or right (-100 to 100, default 0). 100 is the right edge. Only for **Implode** and **Explode**. Has a value curve. |
| **Vertical Offset** | Moves the center of the effect up or down (-100 to 100, default 0). 100 is the top edge. Only for **Implode** and **Explode**. Has a value curve. |
| **Adjust count based on music** | When enabled, the number of meteors follows the volume of the music: **Count** at full volume, and fewer in the quieter sections of the song. Off by default. |
| **Starfield simulation** | Makes the meteors dimmer and slower near the center and brighter and faster away from it, so it looks like flying through the stars. Only for **Implode** and **Explode**. Off by default. |
