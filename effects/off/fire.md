# Fire

![Icon](<../../.gitbook/assets/image (592).png>)

![Sequencer Grid](<../../.gitbook/assets/image (715).png>)

![Fire settings: Height, Hue Shift, Growth Cycles, Grow with music, Location and Style](<../../.gitbook/assets/effect-fire-settings.png>)

The Fire effect draws flames rising from one edge of the model. Used most effectively on models such as a mega tree or a matrix.

Fire has its own colors, from red to yellow. It does not use the colors selected in the Colors window. Use **Hue Shift** to change the color of the flames.

| Option/Settings | Description |
| --- | --- |
| **Height** | Defines how far the flames reach across the model (1 to 100, default 50). Has a value curve. |
| **Hue Shift** | Shifts the color of the flames (0 to 100, default 0). At 0 the fire is red and yellow; higher values move it toward other colors, such as green or blue. Has a value curve. |
| **Growth Cycles** | How many times the flames grow and shrink again over the length of the effect (0.0 to 20.0, default 0.0). At 0 the height does not change. The growth is added to **Height**, up to 50 more at the middle of each cycle. Has a value curve. |
| **Grow with music** | When enabled, the volume of the music sets the height of the flames. **Height** and **Growth Cycles** are then not used and are grayed out. Off by default. |
| **Location** | The edge the flames start from: **Bottom** (default), **Top**, **Left** or **Right**. For example, **Bottom** drives the flames from the bottom to the top. |
| **Style** | <p><strong>New Render Method</strong> (default): the flames carry over from frame to frame, so they rise and drift like real fire. It also renders much faster.</p><p><strong>Old Render Method</strong>: the flames are built again for every frame, so they flicker in place.</p><p>Fire effects in sequences last saved before 2026.15 are set to <strong>Old Render Method</strong>, so they keep their look.</p> |
