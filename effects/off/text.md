# Text

## Text

![Icon](<../../.gitbook/assets/image (619).png>)

![Sequencer Grid](<../../.gitbook/assets/image (819).png>)

![Text effect settings](<../../.gitbook/assets/effect-text-settings.png>)

The Text effect shows text on a model. The text can be fixed, can come from a file or a lyric track, or can be a countdown timer. Adding a `\n` to the text puts the text after it on a new line. All the lines of an effect have the same settings. To control lines separately, put more Text effects on other layers.

The colors come from the palette. The effect works best on a matrix or another model with enough pixels to read the letters. **Tools > Check Sequence** warns about Text effects on model groups, because they often look wrong there.

**Option/Settings**

| Option/Settings | Description |
| --- | --- |
| **Text** | The text to show. |
| **From File** | Shows the text in a text file. Only used when **Text** is empty. |
| **From Lyrics** | Shows the lyrics of a timing track, either by phrase or by word. The list has a **Phrases** and a **Words** entry for each lyric track. Only used when **Text** and **From File** are empty. |
| **Font** | The font, style and size, chosen from the fonts of your computer. The color of the text comes from the palette. |
| **XL Font** | **Use OS Fonts** uses the font above. The other choices are fonts that are built into xLights, from 5x5 to 15x15 pixels, some also thin, bold, narrow or vertical. They may look better on models with few pixels. |
| **Movement** | <p>How the text moves (default <strong>none</strong>): <strong>left</strong>, <strong>right</strong>, <strong>up</strong>, <strong>down</strong>, <strong>vector</strong>, <strong>up-left</strong>, <strong>down-left</strong>, <strong>up-right</strong>, <strong>down-right</strong>, <strong>wavey</strong>, <strong>word-flip</strong>, <strong>left-right</strong> or <strong>up-down</strong>.</p><p><strong>vector</strong> moves the text in a straight line from the start position to the end position during the effect.</p><p><strong>word-flip</strong> shows one word at a time.</p> |
| **Move to center** | The text moves to the center and stops there. Not available when **Movement** is **none**. |
| **Do not repeat** | The text moves across the model once instead of starting again. Not available when **Movement** is **none**. |
| **Speed** | How fast the text moves (0 to 100, default 10). With **word-flip**, this is how many times all the words are shown during the effect. |
| **Effect** | Turns the text: **normal** (the default), **vert text up**, **vert text down**, **rotate up 45**, **rotate up 90**, **rotate down 45** or **rotate down 90**. The two 45 choices do nothing with an **XL Font**. |
| **Count down** | Makes a countdown timer of the text. See [Count Down](text.md#count-down). |
| **Offsets In Pixels** | The positions below are in pixels instead of a percentage of the size of the model. |
| **Color Per Word** | On: each word gets the next color of the palette. Off: each letter gets the next color. |
| **Start Position** | Moves the text sideways (**X-axis**) and up or down (**Y-axis**) (-200 to 200, default 0). 0, 0 is the normal position. |
| **End Position** | Where the text ends. Only used when **Movement** is **vector**. |

{% hint style="info" %}
A font that is on your computer may not be on another one, and then the text looks different there. The fonts in **XL Font** are the same everywhere.

**iPad:** Tap **Font** to choose the font, size, bold and italic. The iPad has its own set of fonts, so for a sequence that you also use on a computer, choose an **XL Font**.
{% endhint %}

{% hint style="success" %}
To stop the text after it has crossed the model once, tick **Do not repeat**. To stop it at a point that you choose, use the **vector** movement and set the start and end positions. It completes that movement in the duration of the effect.
{% endhint %}

### Count Down

Choose the kind of countdown in **Count down** and type the number, time or date in **Text**, without quotes.

| Count down | What to type in Text | What it shows |
| --- | --- | --- |
| **none** | Any text | The text. This is the default. |
| **seconds** | `100` | Counts down from 100 seconds. |
| **minutes seconds** | `15:30` | Counts down from 15 minutes and 30 seconds. |
| **to date 'd h m s'** | `Sat, 25 Dec 2027 00:00:00 -0500` | Days, hours, minutes and seconds, such as `33d 3h 38m 14s` |
| **to date 'h:m:s'** | `Sat, 25 Dec 2027 00:00:00 -0500` | Hours, minutes and seconds, such as `795 : 38 : 14`. Days are counted as hours. |
| **to date 'm' or 's'** | `Sat, 25 Dec 2027 00:00:00 -0500` | Minutes, such as `217 m`. In the last five minutes it shows seconds. |
| **to date 's'** | `Sat, 25 Dec 2027 00:00:00 -0500` | Seconds, such as `13011` |
| **!to date!%fmt** | `!Sat, 25 Dec 2027 00:00:00 -0500!%D days` | Your own text with codes for the time that is left |

Keep **Speed** above 0 for **seconds** and **minutes seconds**. At 0 the countdown does not run.

To put words around a **minutes seconds** countdown, put a slash before and after the time: `The next show begins in /15:30/! Stay Tuned.`

A date must have exactly the form shown here. The last part is the time zone: `-0500` is five hours behind GMT and `+0100` is one hour ahead. Always use numbers. xLights ignores names such as EST and treats the time as GMT. If the date has passed, or if xLights cannot read it, the text is "invalid date".

For **!to date!%fmt**, the first character of the text separates the date from your own text. It can be any character that is not in the date. You can use these codes:

| Code | Is replaced with |
| --- | --- |
| `%D` | Days |
| `%H` | Hours, with the days counted as hours |
| `%M` | Minutes |
| `%S` | Seconds |
| `%E` | Weeks |
| `%%` | A percent sign |

{% hint style="warning" %}
The date countdowns use the time when the sequence is rendered, not the time when it plays. xLights renders faster than it plays, so in the finished sequence the number hardly changes. They are good for text such as the days until Christmas, if you render the sequence again every day. For a countdown that runs while the sequence plays, such as the last minutes before New Year, use **seconds** or **minutes seconds** and start the sequence at the right time.
{% endhint %}

### Text Replace

Specific "Keys" can be used to insert Sequence Settings values into the text. These keys are replaced with the values on the **Meta Data** tab of [Sequence Settings](../../chapters/chapter-five-menus/file/sequence-settings.md#metadata). Only **${FILENAME}** comes from the **Info / Media** tab.

![The text ${COMMENT} in the Text effect shows Cool Song in the preview](<../../.gitbook/assets/effect-text-replace-comment.png>)

![Meta Data tab with Cool Song as the comment](<../../.gitbook/assets/effect-text-sequence-settings-meta-data.png>)

| Replace Key | Sequence Settings Meta Data |
| --- | --- |
| ${TITLE} or ${SONG} | Song |
| ${ARTIST} | Artist |
| ${ALBUM} | Album |
| ${FILENAME} | Media File Name, with its folder |
| ${AUTHOR} | Author |
| ${AUTHOREMAIL} | Email |
| ${COMMENT} | Comment |
| ${URL} | Music URL |
| ${WEBSITE} | Website |

Two more keys change the letters. Put **${UPPER}** anywhere in the text to show all of it in capitals, or **${LOWER}** for small letters.
