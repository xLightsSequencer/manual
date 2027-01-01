# Snowflakes

![Icon](<../../.gitbook/assets/image (971).png>)

![Sequencer Grid](<../../.gitbook/assets/image (33).png>)

![Snowflakes effect settings](<../../.gitbook/assets/effect-snowflakes-settings.png>)

The Snowflakes effect paints a picture of falling snowflakes. It works best with a single color, usually white. Only the first two colors of the palette are used. For types 2 to 5, the first color is the center of the flake and the second color is the arms. Types 1 and 6 to 9 use only the first color. Type 0 mixes all the types, so it uses both.

| Option/Settings | Description |
| --- | --- |
| **Max flakes** | The largest number of flakes on the model at one time (1 to 100, default 5). Has a value curve, but not when **Falling** is **Driving**. |
| **Type** | The shape of the flake (0 to 9, default 1). See the list below. |
| **Speed** | How fast the flakes move (0 to 50, default 10). Has a value curve, but not when **Falling** is **Driving**. |
| **Falling** | <p>How the flakes move.</p><p><strong>Driving</strong> (the default) blows all the flakes across the model at an angle.</p><p><strong>Falling</strong> drops the flakes from the top to the bottom, where they disappear.</p><p><strong>Falling &#x26; Accumulating</strong> drops the flakes and piles them up at the bottom.</p> |
| **Warm up frames** | How many frames the effect runs before it starts to show (0 to 100, default 0). Use it to have flakes on the model from the first moment instead of an empty model. Not available with **Driving**. |

### Snowflake Types

| Type | Shape |
| --- | --- |
| 0 | A random mix of the other types |
| 1 | One pixel |
| 2 | A small plus of five pixels |
| 3 | A bar of three pixels |
| 4 | A larger plus of nine pixels |
| 5 | A flake of thirteen pixels |
| 6 | A square of two by two pixels |
| 7 | A small plus in one color |
| 8 | A diamond |
| 9 | An X |
