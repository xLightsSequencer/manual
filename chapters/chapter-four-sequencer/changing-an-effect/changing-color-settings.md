# Changing Color Settings

## Changing Color Settings

From the **Colors** window, you can change the colors that apply to the effect, as well as the sparkles, brightness and contrast. How effects use the colors is defined by the effect. Some support just one, some support up to 8.

![The Colors window](<../../../.gitbook/assets/sequencer-colors-panel.png>)

{% hint style="info" %}
**iPad:** Select an effect and tap the **Colors** tab on the right. See [Colors on the iPad](#colors-on-the-ipad) at the end of this page.
{% endhint %}

You can open or close the **Colors** window by clicking its icon in the toolbar, or with **Ctrl+F2** (**Cmd+F2** on a Mac).

![Colors button on the windows toolbar](<../../../.gitbook/assets/sequencer-colors-button.png>)

{% hint style="success" %}
You can also open this window from the **View > Windows** menu. You can save all your window positions as a [Perspective](../../chapter-five-menus/view/perspective-definition.md) for easy recall.
{% endhint %}

If one effect is selected, it changes while you change the window. To give all the selected effects the same colors, click the menu button (three lines) next to the palette list and choose **Update Palette**. This applies everything in the window, so the sparkles, the brightness and the other sliders too.

![Menu of the Colors window with Update Palette boxed](<../../../.gitbook/assets/sequencer-colors-menu-update-palette.png>)

From top to bottom the window has:

| Option | Description |
| --- | --- |
| Reset panel when changing effects | When ticked (the default), the window goes back to its defaults each time you add a new effect or select another one. Untick it to give new effects the colors you see now. |
| Colors | Eight colors. Each has a check box to use it in the effect, the color itself, a padlock and a button for the type of [color curve](#types-of-color-curves). The padlock keeps the color when you use the dice in the **Effect Settings** window. |
| Small buttons right of the colors | Reverse the order of the colors, or shift them one place to the left or to the right. |
| Palette list and menu button | See [Color Palettes](#color-palettes). |
| Chroma Key | Makes one color see-through, so that the layers below show there. Tick the box on the right, choose the color (black by default) and use the slider to include colors that are close to it (1 to 255, default 1). |
| Sparkles | Adds flashing pixels to the effect (0 to 200, default 0). Has a value curve. |
| Sparkles reflect music | The number of sparkles follows the loudness of the music. The button beside it sets the color of the sparkles (white by default). |
| Brightness | Makes the effect darker or brighter, in percent (0 to 400, default 100). Has a value curve. |
| Contrast | Makes the difference between dark and bright pixels larger or smaller (-100 to 100, default 0). |
| Brightness Level | Dims mixed colors, so that a pixel that lights two or three of its colors uses about the same power as a pixel that lights one. |
| Hue | Shifts all the colors around the color wheel (-100 to 100, default 0). Has a value curve. |
| Saturation | Makes the colors paler or stronger (-100 to 100, default 0). Has a value curve. |
| Value | Makes the colors darker or lighter (-100 to 100, default 0). Has a value curve. |

Use the **Sparkles** slider to increase the sparkles for the effect.

![Sparkles and Sparkles reflect music boxed in the Colors window](<../../../.gitbook/assets/sequencer-colors-sparkles.png>)

Use the **Brightness** slider to increase or decrease the brightness of the effect.

![Brightness boxed in the Colors window](<../../../.gitbook/assets/sequencer-colors-brightness.png>)

## Changing Colors

To change the colors used by an effect, select the effect, and click the color that needs to be modified.

![First color boxed in the Colors window](<../../../.gitbook/assets/sequencer-colors-first-swatch.png>)

A color window opens. The effect shows the new color while you choose. **Cancel** brings the old color back.

{% tabs %}
{% tab title="Windows" %}
The Windows color window opens.

![Windows color window](<../../../.gitbook/assets/image (145).png>)

You can create custom colors by clicking **Define Custom Colors** and typing the red, green and blue values.

![Windows color window with the custom color fields boxed](<../../../.gitbook/assets/image (402).png>)
{% endtab %}

{% tab title="Mac" %}
The color window of macOS opens.
{% endtab %}

{% tab title="iPad" %}
Tap the color on the **Colors** tab. The color picker of iPadOS opens.
{% endtab %}

{% tab title="Linux" %}
The color window of your desktop opens.
{% endtab %}

{% endtabs %}

{% hint style="info" %}
On Windows, Mac and Linux you can use the color picker of xLights instead. Tick **Use custom color picker** in **Preferences > [Other](../../chapter-five-menus/file/settings/other.md)**. It has fields for hue, saturation, brightness, red, green, blue and the hex code, shows the old and the new color next to each other, and keeps your recent colors. **Randomize** picks a color for you, **Reset** goes back to the old color, and **System Picker...** opens the color window of your computer.
{% endhint %}

You can also drag a color from one place in the window to another, or drag it from the **Color Dropper** window (**View > Windows > Color Dropper**).

To change the colors of several effects, hold **Ctrl** (**Cmd** on a Mac) and select the effects. Once you have changed the colors, choose **Update Only Colors** in the menu of the **Colors** window. It will modify just the colors for all selected effects. The sparkles, brightness and other sliders of each effect stay as they are.

![Menu of the Colors window with Update Only Colors boxed](<../../../.gitbook/assets/sequencer-colors-menu-update-only-colors.png>)

With more than one effect selected, xLights asks first. To stop the question, tick **Hide Color Update Warning** in **Preferences > [Effects Grid](../../chapter-five-menus/file/settings/effects-grid.md)**.

## Color Palettes

**Save Palette** and **Save Palette As** in the menu save the current colors for future use as a color palette. **Save Palette As** asks for a name. It can have letters and digits only. **Save Palette** names the files itself: PAL001, PAL002 and so on. The palettes are stored in the **Palettes** folder of the current show folder.

![Palette list and menu button, with Save Palette and Save Palette As boxed](<../../../.gitbook/assets/sequencer-colors-menu-save-palette.png>)

The drop-down list has your saved palettes and the palettes that come with xLights.

![Palette list opened, with a row of colors for each palette](<../../../.gitbook/assets/sequencer-colors-palette-list.png>)

Choose a palette and then **Delete Palette** to delete its file. This works only for the palettes in your show folder, not for the ones that come with xLights. If you hover over the color palette, the file name will appear.

![Palette list with the file name of a palette in a tooltip](<../../../.gitbook/assets/image (886).png>)

**Import Palette** makes a palette from text. Type or paste one to eight color codes with commas between them, for example `#FF0000,#00FF00,#FFFFFF`.

**Generate Palette** lets an AI service suggest the colors. You only see it when a service that can do this is set up in **Preferences > [Services](../../chapter-five-menus/file/settings/services.md)**. Choose **A song** and type the title and the artist, or choose **Your own description**. Click **Generate**, and then **Use Palette** if you like the result.

## Color Curves

This functionality enables a color to change within an effect. Where previously the same color would have been displayed for the whole effect, it can now change during the effect.

As an example, drop a Bars effect against a model on the grid.

After selecting the required colors (white, red and green in this example), right-click on the first color.

![Colors window with white, red and green ticked](<../../../.gitbook/assets/sequencer-colors-three-colors.png>)

The **Color Curve** window is displayed.

![Color Curve window with one marker](<../../../.gitbook/assets/sequencer-color-curve-one-color.png>)

The curve starts with one marker in the middle, in the color you right-clicked (white here).

Move the marker to the far left. Then click further to the right in the curve. This creates another marker. Double-click on that marker and select blue as a color.

You now have a color that starts white and turns blue over the duration of the effect.

![Color Curve window going from white to blue](<../../../.gitbook/assets/sequencer-color-curve-white-to-blue.png>)

You can drag the markers to control where the color changes. The base of the selected marker is yellow. **Delete** removes it, and **Ctrl+Z** (**Cmd+Z** on a Mac) undoes the last change. Click **OK** to use the curve.

| Option | Description |
| --- | --- |
| Blend mode | **Gradient** goes smoothly from one color to the next. **None** changes sharply at each marker. **Random** picks between the colors at random. |
| Flip Colors | Turns the curve around, so that the first color comes last. |
| Presets | Click one to load it. |
| Load... | Loads a color curve file (.xcc). |
| Export... | Saves the curve as a color curve file (.xcc). |

For effects that have a **Colors** option with the choice **Palette** (such as the Butterfly), **Palette** must be selected for the colors to come into play.

You can select any one of the color curves under **Presets** by clicking on it. Its colors will be copied into the curve above and you can then use the markers to adjust them.

![Color Curve window with a rainbow preset, boxed in the list](<../../../.gitbook/assets/sequencer-color-curve-preset.png>)

You can export a color curve by clicking on the **Export...** button. You will be prompted for a name and a place, and a .xcc file is saved there. The list of presets shows the files in your show folder, in its **colorcurves** folder, and the ones that come with xLights.

Similarly you can load a previously exported color curve file by clicking on the **Load...** button and selecting the .xcc file.

### Types of Color Curves

Color curves can be time based or spatial. A time based color curve will change color over the duration of the effect, while a spatial color curve changes over the width or height of the model. A spatial color curve has a direction. The icon below the color shows what type of color curve is selected. Click the icon to change the type. A clock is time based and an arrow is used for a spatial color curve. The direction of the arrow represents the direction of the color curve.

![Color curve type buttons with a clock and an arrow, boxed](<../../../.gitbook/assets/sequencer-color-curve-types.png>)

The types you can choose depend on the effect:

* **Time** works with every effect that uses the colors of the palette.
* **Right**, **Down**, **Left** and **Up** work with Bars, On, Shimmer, Single Strand and Spirals (with **Blend** off).
* **Radial In**, **Radial Out**, **Clockwise** and **Counter clockwise** work with Fan, On, Pinwheel, Ripple and Shockwave.

Some effects don't use the palette at all, for example DMX, Glediator, Pictures and Video. Color curves do nothing there.

## Single Channel Colors

Single channel colors react only to the color that they are defined as. If you define them as single color blue then it will only react to the blue channel. You can set any color and it will route the blue portion of that color to that model.

If you send white (R=255, G=255, B=255) to a single color blue model then it will turn fully blue. If you send blue it will turn fully blue. If you send red or green it won't turn on at all. If you send pink, which is R=255, G=0, B=128, you will get a half brightness blue.

You can therefore include those single color models inside a group and they will react to the colors dropped on the group. Any of the "blue" components of the RGB values assigned to that model will cause it to fire at the associated brightness of the component.

The strings will light up with the intensity of the color for each channel. So if you send purple (R=128, G=0, B=128), that will light up all the red and blue strings but only at about 50% intensity.

{% hint style="success" %}
If you just want a string to turn on at full brightness without worrying about it then use white.
{% endhint %}

## Colors on the iPad

The **Colors** tab shows the eight colors under each other, each with a switch to use it.

* Tap a color to change it. Press and hold it for **Edit as Gradient…**, which makes a color curve. **Convert to Plain Colour** takes the curve away again.
* In the gradient window, tap an empty place to add a point and drag a point to move it. The selected point has its own color, position and **Delete Point**. **Load Preset…**, **Save As Preset…** and **Export…** use the same .xcc files as the desktop.
* The "…" menu has **Save Palette**, **Save Palette As…**, **Load Saved Palette…**, **AI Generate Palette…**, **Import from Text…**, **Reverse Colors**, **Shift Left** and **Shift Right**. With several effects selected it also has **Update Palette** and **Update Only Colors**.
* The iPad has no padlocks beside the colors.
