# Pictures

![Icon](<../../.gitbook/assets/image (783) (1).png>)

![Sequencer Grid](<../../.gitbook/assets/image (674).png>)

{% tabs %}
{% tab title="Start Position" %}
![Settings of the Pictures effect with the Start Position tab open](<../../.gitbook/assets/effect-pictures-start-position.png>)
{% endtab %}

{% tab title="End Position" %}
![Settings of the Pictures effect with the End Position tab open and Movement set to vector](<../../.gitbook/assets/effect-pictures-end-position.png>)
{% endtab %}

{% tab title="Start Scale" %}
![Settings of the Pictures effect with the Start Scale tab open](<../../.gitbook/assets/effect-pictures-start-scale.png>)
{% endtab %}

{% tab title="End Scale" %}
![Settings of the Pictures effect with the End Scale tab open](<../../.gitbook/assets/effect-pictures-end-scale.png>)
{% endtab %}
{% endtabs %}

The Pictures effect shows an image (gif, bmp, jpg, png, webp or svg) on a model, still or moving. Animated GIF files play. If you don’t want the original (white) background of the image, save the image as a PNG or GIF file with a transparent background.

## Choose the image

Place the Pictures effect on the timing cells where you want it, and click on it in the grid. Then use the buttons at the top of the settings:

* **Select...** opens a window with the images that are already in the sequence. Pick one, or click **Add from Disk...** to choose a file.
* The clear button beside **Select...** (on a Mac it has a minus sign) removes the image from the effect.
* **AI Generate...** creates an image from a description. It needs an AI service that can make images, which you set up in [Preferences > Services](../../chapters/chapter-five-menus/file/settings/services.md). The new image is embedded in the sequence.

A preview of the image is shown beside the buttons, and its file name below them.

If the image is larger than the model in both directions and **Scaling** is still **No Scaling**, xLights changes it to **Scale To Fit**.

Images can be embedded in the sequence file itself, which makes the sequence easier to move to another computer. You manage them on the **Media** tab of [Sequence Settings](../../chapters/chapter-five-menus/file/sequence-settings.md).

To draw or change an image inside xLights, use the [Pixel Editor](../../chapters/chapter-four-sequencer/pixel-editor.md) in the **Effect Assist** pane.

{% hint style="info" %}
**iPad:** The AI button shows only when an image service is turned on. When you add an image, the iPad can offer to make it smaller first: choose **Resize** or **Skip**. It doesn't change **Scaling** for you when the image is larger than the model. There is no pixel editor on the iPad.
{% endhint %}

## Settings

| Option/Settings | Description |
| --- | --- |
| **Movement** | <p>How the image moves across the model: none (default), left, right, up, down, up-left, down-left, up-right, down-right, up once, down once.</p><p>Special options: peekaboo, peekaboo 90, peekaboo 180, peekaboo 270, wiggle, zoom in, flag wave, tile-left, tile-right, tile-down and tile-up.</p><p>vector moves the image from the start position to the end position.</p> |
| **Movement Speed** | How fast the image moves during the effect (0 to 20, default 1.0). |
| **Frame Rate Adj** | Speeds up or slows down an animated GIF (0 to 20, default 1.0). |
| **Offsets In Pixels** | The start and end positions are numbers of pixels instead of percentages. |
| **Scaling** | <p>"No Scaling" The image keeps its size, and what doesn't fit on the model is cut off.</p><p>"Scale To Fit" The image is resized to your model. The height and the width are scaled independently.</p><p>"Scale Keep Aspect Ratio" The image is resized to your model, but the height and the width are scaled together to keep the original aspect ratio.</p><p>"Scale Keep Aspect Ratio Crop" The same, but the image fills the whole model and the rest is cut off.</p> |
| **Shimmer** | Turns off random pixels of the image in each frame. |
| **Loop Animated GIF** | When ticked, the GIF plays at its own speed, again and again until the effect ends. When not ticked, it plays once, and its speed is changed to fit the length of the effect. Only for images with several frames. |
| **Suppress GIF Background** | Makes the background color of the GIF transparent. On by default. Only for images with several frames. |
| **Transparent Black** | Makes black pixels transparent. The slider sets up to what level a pixel counts as "black" (0 to 300, default 0). |
| **Start Position: X-axis Center, Y-axis Center** | Position of the image, if you don't want it in the center of the model (-100 to 100, default 0). Both have a value curve, except with the movement vector. |
| **Start Position: Wrap X** | What leaves the model on one side comes back on the other side. |
| **End Position: X-axis Center, Y-axis Center** | Where the image ends up (-100 to 100, default 0). Works only when **Movement** is vector. |
| **Start Scale** | Size of the image at the start of the effect, in percent (0 to 1000, default 100). Works only when **Scaling** is No Scaling. |
| **End Scale** | Size of the image at the end of the effect, in percent (0 to 1000, default 100). The size changes evenly in between. Works only when **Scaling** is No Scaling. |

{% hint style="success" %}
The playback rate is influenced by the length of the effect. So if you change the time length of your effect and have an image that is non stationary, the rate of movement will adjust according to the new time length.
{% endhint %}

{% hint style="danger" %}
If the model turns solid red, xLights can't find or can't read the image. This happens when you move or delete the file. Put the file back or choose it again. An image that is embedded in the sequence can't get lost this way.
{% endhint %}
