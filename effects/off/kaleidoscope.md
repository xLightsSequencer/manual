# Kaleidoscope

![Icon](<../../.gitbook/assets/image (441).png>)

![Sequencer Grid](<../../.gitbook/assets/image (787).png>)

![Kaleidoscope settings with the note about the Canvas option at the top](<../../.gitbook/assets/effect-kaleidoscope-settings.png>)

The Kaleidoscope Effect is a canvas mode effect. By itself it does nothing. It must be placed above another effect and it will modify the output. A Kaleidoscope will sample a section of the underlying effect and mirror it into a symmetrical pattern. A "Square" kaleidoscope type will use a square shaped sample area and a triangle type will use a triangle shaped area. The "Size", "Center X", and "Center Y" determine the location/size of the sampling area.

{% hint style="info" %}
The effect needs the **Canvas** check box in the [Layer Blending](../../chapters/chapter-four-sequencer/layers/layer-blending.md) window. xLights normally ticks it for you when you use this effect. If the Kaleidoscope does nothing, check that it is ticked. Check Sequence also warns you when it is off.
{% endhint %}

| Option/Settings | Description |
| --- | --- |
| **Kaleidoscope Type** | <p>Selects the kaleidoscope pattern:</p><ul><li><strong>Triangle</strong> (default) and <strong>Square</strong> mirror the sampling area at its edges.</li><li><strong>Square 2</strong> is another way of mirroring a square.</li><li><strong>6-Fold</strong>, <strong>8-Fold</strong> and <strong>12-Fold</strong> mirror triangles of different shapes, for patterns with more symmetry.</li><li><strong>Radial</strong> repeats segments around the center.</li></ul> |
| **Center X** | Center X of the sampling area, as a percentage of the width (0 to 100, default 50). Has a value curve. |
| **Center Y** | Center Y of the sampling area, as a percentage of the height (0 to 100, default 50). Has a value curve. |
| **Size** | Size of the sampling area in pixels (2 to 100, default 5). Smaller values give more repeats, larger values fewer and bigger ones. With **Radial** it is the number of segments instead, so larger values give more repeats. Has a value curve. |
| **Rotation** | Rotation of the pattern in degrees (0 to 359, default 0). Has a value curve. |
