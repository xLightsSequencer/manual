# Ripple

![Icon](<../../.gitbook/assets/image (1027).png>)

![Sequencer Grid](<../../.gitbook/assets/image (875).png>)

![Settings of the Ripple effect with a Lines draw style selected](<../../.gitbook/assets/effect-ripple-settings.png>)

The Ripple effect generates a ripple like spreading movement of color similar to when an object is dropped into water. One or multiple colors can be used for the effect.

Start with **Draw Style**, because it decides which other settings you can use. **Old** is the simple ripple. All other styles draw several rings and let you set their size, spacing, twist and movement.

With Old, the color changes through the palette while the shape moves. With the other styles, the first color is for the shape, the second for the rings, and the third for the filled area.

| Option/Settings | Description |
| --- | --- |
| **Draw Style** | <p>Old (default): one shape that grows or shrinks.</p><p>Lines draws only outlines, Solid fills the shapes, and Highlight fills them and shows the edges.</p><p>Each of these comes as Inward, Outward or Both, which is the side of the shape on which the rings are added. With Ripple at the end, the rings get farther apart as they get farther from the shape.</p> |
| **Object** | The shape: Circle (default), Square, Triangle, Star, Polygon, Heart, Tree, Candy Cane, Snow Flake, Crucifix, Present or SVG. |
| **SVG File** | The drawing for the object SVG. On the iPad this setting is called **SVG**. Use a simple drawing. SVG doesn't work with the draw style Old: when you choose SVG, xLights changes the style to Lines Outward. |
| **Movement** | Explode (default) moves outward, Implode moves inward, and None stands still. With the draw style Old, None moves outward like Explode. |
| **Scale** | <p>Size of the ripple, in percent (0 to 500, default 100).</p><p>Has a value curve. Not with the draw style Old.</p> |
| **Outline** | <p>Thickness of the shape itself (0 to 10, default 1). The rings around it stay thin.</p><p>Has a value curve. Not with the draw style Old.</p> |
| **Ripples** | <p>Number of rings (1 to 100, default 3). With the draw style Old, it is the thickness of the shape.</p><p>Has a value curve.</p> |
| **Spacing** | <p>Distance between the rings (0.1 to 40, default 1).</p><p>Has a value curve. Not with the draw style Old.</p> |
| **Cycle Cnt** | <p>How often the shape explodes or implodes during the effect (0 to 30, default 1).</p><p>Has a value curve.</p> |
| **Points** | Number of points or sides (3 to 8, default 5). Only for Star, Snow Flake and Polygon. |
| **Rotation** | <p>Turns the shape (-360 to 360, default 0).</p><p>Has a value curve. With the draw style Old, only for Star, Snow Flake and Polygon.</p> |
| **Twist** | <p>Turns each ring a little more than the one before (-45 to 45, default 0).</p><p>Has a value curve. Not with the draw style Old.</p> |
| **X Center**, **Y Center** | <p>Moves the center of the ripple (-100 to 100, default 0).</p><p>Both have a value curve.</p> |
| **Velocity** | <p>Shifts each ring a little from the one before, as if the center of the ripple moved (0 to 30, default 0).</p><p>Has a value curve. Not with the draw style Old.</p> |
| **Direction** | <p>The direction for Velocity, in degrees (-360 to 360, default 0). It has no effect while Velocity is 0.</p><p>Has a value curve. Not with the draw style Old.</p> |
| **3D** | Fades the rings to give an impression of depth. |
| **Timing Track** | Starts a ripple at each mark of this timing track, instead of repeating over the whole effect. **Cycle Cnt** is then the number of ripples after each mark. |
| **Filter** | Uses only the marks whose label contains this word. Leave it empty to use all marks. |
| **Regex** | Treats the filter as a regular expression, which can match any part of the label. |
| **Duration (ms)** | How long each ripple lasts after its mark, in milliseconds (50 to 5000, default 1000). Only with a timing track. |
