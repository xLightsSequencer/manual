# Shape

![Icon](<../../.gitbook/assets/image (871).png>)

![Sequencer Grid](<../../.gitbook/assets/image (1141).png>)

{% tabs %}
{% tab title="Shape" %}
![Shape tab of the Shape effect](<../../.gitbook/assets/effect-shape-shape.png>)
{% endtab %}

{% tab title="Size" %}
![Size tab of the Shape effect](<../../.gitbook/assets/effect-shape-size.png>)
{% endtab %}

{% tab title="Motion" %}
![Motion tab of the Shape effect](<../../.gitbook/assets/effect-shape-motion.png>)
{% endtab %}

{% tab title="Triggers" %}
![Triggers tab of the Shape effect](<../../.gitbook/assets/effect-shape-triggers.png>)
{% endtab %}
{% endtabs %}

The shape effect displays different geometric shapes. You can use the predefined shapes, a character from a font such as an emoji, or an SVG file.

The effect panel groups its settings into Shape, Size, Motion, and Triggers tabs to make the large number of options easier to navigate.

## Shape

| Option/Settings | Description |
| --- | --- |
| **Object to Draw** | The shape: Circle (default), Ellipse, Triangle, Square, Pentagon, Hexagon, Octagon, Star, Heart, Tree, Snowflake, Candy Cane, Random, Crucifix, Present, Emoji or SVG. Random uses a different shape each time. |
| **Character** | Only for Emoji. The font button chooses the font. The number is the code of the character (default 127876, a Christmas tree). The preview shows it. **Browse...** opens the **Choose a Character** window with all characters. Its **Go to** list jumps to the emoji, arrows or symbols. Right-click the preview for a list of often used symbols. |
| **Skin Tone** | Skin tone for emoji that have one: Default, Light, Medium Light, Medium, Medium Dark or Dark. |
| **SVG File** | The drawing to use when **Object to Draw** is SVG. |

{% hint style="info" %}
**iPad:** The settings are called **Character Font** and **Character Code**. Type the code of the character or step through them; there is no table to browse.
{% endhint %}

## Size

| Option/Settings | Description |
| --- | --- |
| **Thickness** | Thickness of the outline (1 to 100, default 1). Not for Snowflake and Emoji. Has a value curve. |
| **Count** | Number of shapes at a time (1 to 100, default 5). Not used when the shapes are fired with music or a timing track. Has a value curve. |
| **Start Size** | Size of a new shape (0 to 100, default 1). Has a value curve. |
| **Random initial shape sizes** | The shapes at the start of the effect have random sizes, so that they don't all grow in step. On by default. |
| **Growth** | How much a shape grows during its life (-100 to 100, default 10). Negative values make it shrink. Has a value curve. |
| **Points** | Number of points of a star (2 to 9, default 5). For Ellipse, this setting is called **Ratio** and sets how flat the ellipse is. |
| **Rotation** | Turns the shape (0 to 360, default 0). Not for Circle, Candy Cane, Random, Emoji and SVG. Has a value curve, which you can use to make the shapes spin. |

## Motion

| Option/Settings | Description |
| --- | --- |
| **Velocity** | How fast the shapes move across the model (0 to 20, default 0). Has a value curve. |
| **Direction** | Where the shapes move to (0 to 359, default 90). 0 is right, 90 is up, 180 is left, 270 is down. Has a value curve. |
| **Lifetime** | How long a shape lasts, in percent of the length of the effect (1 to 100, default 5). Has a value curve. |
| **Random Location** | Shapes appear at random places. On by default. |
| **Random movement** | Each shape moves at a random speed in a random direction. **Velocity** and **Direction** are then not used. |
| **Fade Away** | Fades each shape over its lifetime. On by default. |
| **Hold Color** | Each shape keeps its color for its whole life. When it is off, the color follows the palette. On by default. Not for SVG. |
| **X Center**, **Y Center** | Where the shapes appear (0 to 100, default 50). Works only when **Random Location** is off. Both have a value curve. |

## Triggers

| Option/Settings | Description |
| --- | --- |
| **Fire with music** | A new shape appears when the music is loud. |
| **Trigger level** | How loud the music must be (0 to 100, default 50). A lower value reacts to quieter music. |
| **Fire with timing track** | A new shape appears at each mark of a timing track. If **Fire with music** is ticked too, the timing track is used. |
| **Timing Track** | The timing track to use. |
| **Filter Label** | Uses only the marks whose label contains this word. Leave it empty to use all marks. |
| **Reg** | Treats the filter as a regular expression, which can match any part of the label. |
