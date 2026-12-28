# Image Model

### Image Model

![Image model of a blow-mold snowman in the Layout preview](<../../../.gitbook/assets/layout-image-model-preview.png>)

The Image Model is used to represent props like blow-molds, inflatables or incandescent cutouts/wire-frames that light up as a whole. You load a picture of the prop and xLights will illuminate the picture based on the channel value. The Off Brightness can be set above zero (10 in the example) so the prop is still visible in the layout when the channel is off.

A new Image model is a single white channel. It also works with RGB lights, for example an inflatable with an RGB flood light on it: change **String Type** under **String Properties**. The Model Preview and the House Preview then show the picture in gray and tint it with the color of the effect. The whole model is one node, so it can't show patterns or movement.

To add one, click the **Image** button above the preview on the Layout tab, then drag in the preview. **Esc** cancels. Then choose the picture in the **Image** row.

{% hint style="info" %}
**iPad:** open **Tools > Edit Layout...**, tap the **+** button, choose **Image** and tap where the model goes. The settings are the same. Tap the folder button in the **Image** row to choose the picture.
{% endhint %}

![Image model settings with a picture chosen and Off Brightness at 10](<../../../.gitbook/assets/layout-image-model-settings.png>)

{% hint style="info" %}
If a photo from a phone or camera appears on its side, rotate it in a picture editor and save it again. The Image model doesn't use the rotation information stored in the photo.
{% endhint %}

## Model Settings

| **Options/Setting** | **Description** |
| --- | --- |
| **Image** | The picture file used to represent the prop: PNG, BMP, JPG/JPEG or GIF. WebP pictures can be chosen but don't show; save them as PNG first. |
| **Off Brightness** | Brightness of the picture when the channel is off, so the prop stays visible in the layout (0 to 200, default 80). 100 is the normal brightness of the picture, which it has when the channel is fully on. Choose a low value such as 10 to see clearly whether the prop is on. At 100 there is no difference, and above 100 the prop looks brighter when it is off. |
| **Read White As Alpha** | When enabled, the white, gray and black parts of the picture become see-through depending on how dark they are: white stays solid, gray is partly see-through and black disappears. Use it to remove a black background. Colored parts don't change. |

The rows below these are the same for every model. See [Model Settings](model-attribute/README.md). **Strand/Node Names**, **Faces**, **Dimming Curves**, **States**, **SubModels**, **Pixel Size**, **Pixel Style** and **Black Transparency** are gray because they make no sense for a picture. On the desktop there is no Wiring View for this model.

### The Picture Is Missing

If you see a red box with an X instead of the picture, no picture is chosen, or xLights can't find or read the file. Choose it again in the **Image** row. **Tools > Check Sequence** reports missing pictures too, and warns about pictures outside the show, media and resource folders. Keep the picture in your show folder or a media folder, so that it is still found on another computer.
