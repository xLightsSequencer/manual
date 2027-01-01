# Layer Blending

## Layer Blending

![The Layer Blending window](<../../../.gitbook/assets/sequencer-layer-blending-panel.png>)

The **Layer Blending** window sets how the effect you selected is combined with the layers below it, and how it starts and ends. It can be opened by clicking its icon in the toolbar, with **Ctrl+F4** (**Cmd+F4** on a Mac), or with **View > Windows > Layer Blending**.

![Layer Blending button on the windows toolbar](<../../../.gitbook/assets/sequencer-layer-blending-button.png>)

{% hint style="info" %}
**iPad:** Select an effect and tap the **Blending** tab on the right. It has the same layer methods and transitions.
{% endhint %}

#### Reset panel when changing effects

![Reset panel when changing effects check box](<../../../.gitbook/assets/sequencer-layer-blending-reset.png>)

This will reset the Layer Blending window back to default every time you select or create a new effect. Checked is the recommended setting for most users.

## Layer Blending

![Layer method list and the question mark button](<../../../.gitbook/assets/sequencer-layer-blending-method.png>)

The layer method allows the user to dictate how effects on multiple layers will be merged together for a model/group/submodel.

When setting the layer method, the current layer is considered Effect 1 and what is below it is considered Effect 2.

Click the question mark (**?**) button for a short explanation of each method.

{% hint style="success" %}
Put two effects on a model and step through each of the layering modes to see what they will look like. Experience is much better than reading about it.
{% endhint %}

| Method | What you see |
| --- | --- |
| Normal | Effect 1 drawn over Effect 2. Where Effect 1 is black, Effect 2 shows. This is the default. |
| Effect 1 | Only Effect 1. The mix slider blends in Effect 2. |
| Effect 2 | Only Effect 2. The mix slider blends in Effect 1. |
| 1 is Mask | Effect 2, but black where Effect 1 is lit. |
| 2 is Mask | Effect 1, but black where Effect 2 is lit. |
| 1 is Unmask | Effect 2 only where Effect 1 is lit, with the brightness of Effect 1. |
| 2 is Unmask | Effect 1 only where Effect 2 is lit, with the brightness of Effect 2. |
| 1 is True Unmask | Effect 2 only where Effect 1 is lit, with its own brightness. |
| 2 is True Unmask | Effect 1 only where Effect 2 is lit, with its own brightness. |
| 1 reveals 2 | Effect 1 where it is lit, and Effect 2 everywhere else. |
| 2 reveals 1 | Effect 2 where it is lit, and Effect 1 everywhere else. |
| Shadow 1 on 2 | Effect 2, with its colors shifted where Effect 1 is lit. |
| Shadow 2 on 1 | Effect 1, with its colors shifted where Effect 2 is lit. |
| Layered | Effect 2, with Effect 1 only in the places where Effect 2 is black. |
| Average | The average of the two where both are lit. Elsewhere the one that is lit. |
| Bottom-Top | Effect 1 on the bottom half and Effect 2 on the top half. |
| Left-Right | Effect 1 on the left half and Effect 2 on the right half. |
| Highlight | Effect 2, with the color of Effect 1 where both are lit. |
| Highlight Vibrant | Effect 2, with Effect 1 added to it where Effect 2 is lit. |
| Additive | The red, green and blue values of both added together. |
| Subtractive | Effect 2 minus Effect 1. |
| Brightness | The two multiplied, so that one sets the brightness of the other. |
| Max | The highest red, green and blue value of the two. |
| Min | The lowest red, green and blue value of the two. |

In these pictures the upper row in the grid is Effect 1 and the lower row is Effect 2.

| ![Mega tree with the method 1 is Mask](<../../../.gitbook/assets/sequencer-blend-1-is-mask.png>) | ![Mega tree with the method 2 is Mask](<../../../.gitbook/assets/sequencer-blend-2-is-mask.png>) |
| --- | --- |
| 1 is Mask | 2 is Mask |

| ![Mega tree with the method 1 is Unmask](<../../../.gitbook/assets/sequencer-blend-1-is-unmask.png>) | ![Mega tree with the method 2 is Unmask](<../../../.gitbook/assets/sequencer-blend-2-is-unmask.png>) |
| --- | --- |
| 1 is Unmask | 2 is Unmask |

| ![Mega tree with the method 1 reveals 2](<../../../.gitbook/assets/sequencer-blend-1-reveals-2.png>) | ![Mega tree with the method 2 reveals 1](<../../../.gitbook/assets/sequencer-blend-2-reveals-1.png>) |
| --- | --- |
| 1 reveals 2 | 2 reveals 1 |

| ![Mega tree with the method Shadow 1 on 2](<../../../.gitbook/assets/sequencer-blend-shadow-1-on-2.png>) | ![Mega tree with the method Shadow 2 on 1](<../../../.gitbook/assets/sequencer-blend-shadow-2-on-1.png>) |
| --- | --- |
| Shadow 1 on 2 | Shadow 2 on 1 |

| ![Mega tree with the method Layered](<../../../.gitbook/assets/sequencer-blend-layered.png>) | ![Mega tree with the method Average](<../../../.gitbook/assets/sequencer-blend-average.png>) |
| --- | --- |
| Layered | Average |

| ![Mega tree with the method Bottom-Top](<../../../.gitbook/assets/sequencer-blend-bottom-top.png>) | ![Mega tree with the method Left-Right](<../../../.gitbook/assets/sequencer-blend-left-right.png>) |
| --- | --- |
| Bottom-Top | Left-Right |

### Morph

This is not to be confused with the Morph effect. This is a layering option that can be applied to any two effects.

![Morph check box and mix slider boxed](<../../../.gitbook/assets/sequencer-layer-blending-morph.png>)

The **Morph** check box moves the mix slider from one end to the other for you, over the length of the effect. With the method **Normal** or **Effect 2**, Effect 1 will magically 'morph' into Effect 2. You will not see Effect 2 at the beginning, and you will not see Effect 1 at the end. Somewhere near the middle you will see a mix of the two. With the method **Effect 1** it goes the other way.

### Suppress Effect Until Frame

This will hide the effect for the specified number of frames and display it when that number is reached (0 to 999999, default 0). This can be used to "warm up" an effect and hide the undesired beginning frames.

### Freeze Effect At Frame

This will pause or stop an effect at the specified frame and hold that frame and display it until the end of the effect. The default of 999999 means never.

### DMX Channels

This setting is for fixtures that have light channels as well as other channels, such as flame, smoke, snow and bubble machines, fountains, light bars and servos. It has no effect on pixel models.

| Option | Description |
| --- | --- |
| All | The effect sets all the channels of the fixture. This is the default. |
| Output Only | The effect sets everything except the light: for example the height, the valve or the aim. |
| Lights Only | The effect sets only the colors of the light. |

On flame, cold spark and CO2 machines, only the [SFX](../../../effects/off/sfx.md) and DMX effects can fire the machine, unless **Allow Pixel Effects To Fire** is ticked for the model on the Layout tab.

The channels an effect doesn't set stay as the layers below leave them. So you can put the color on one layer and the movement on another.

## Transitions

There are 22 layer blending transition choices. Using the transitions will help you bridge between effects providing a way to smooth out abrupt changes between different effects. A stylistic use would be between sections of a song such as the chorus to verse or verse to verse. Keep in mind that a transition happens inside the effect, at its start or its end. It doesn't reach into the effect before or after it.

![Transition settings boxed, with the Out Transition tab open](<../../../.gitbook/assets/sequencer-layer-blending-transitions.png>)

These transitions are common in the video editing world, and should be visually familiar to anyone who’s used video editing software or anyone who’s watched anything on TV in the past 20 years.

Set the start of the effect on the **In Transition** tab and its end on the **Out Transition** tab. Both have the same settings:

| Option | Description |
| --- | --- |
| List at the top | The type of transition. The default is **Fade**. |
| Time (s) | How long the transition takes, in seconds. Choose a value from the list or type one. At 0.00 there is no transition and the settings below are off. |
| Adjustment | Changes the look of the transition (0 to 100, default 50). What it does is in the table below. Has a value curve. |
| Reverse | Turns the direction around. |
| Blur | Softens the edge of the transition, so the change between effects is less abrupt (0 to 25, default 0). |

A setting that the chosen type doesn't use can't be changed. **Blur** works with Wipe, Clock, From Middle, Square Explode, Circle Explode, Blinds, Blend, Slide Checks, Slide Bars and Blobs.

{% hint style="success" %}
If **Reset panel when changing effects** is off, the transition will apply to all future effects placed. Be sure to reset the transition times back to 0 if you do not wish that.
{% endhint %}

| Transition | Description | Adjustment | Reverse |
| --- | --- | --- | --- |
| Fade | The effect will gradually disappear or appear. | No | No |
| Wipe | A line travelling from one side of the frame to another will cause the effect to appear or disappear. | The side where the line starts. On **Out Transition** 0 is from the top, 25 from the left, 50 from the bottom and 75 from the right. On **In Transition** 0 is from the bottom, 25 from the right, 50 from the top and 75 from the left. | Yes |
| Clock | This uses a circular motion as the hand of a clock from the center of the model to wipe the effect in or out. | The starting position, clockwise from the top. | Wipes counterclockwise. |
| From Middle | This is a curtain type wipe from the middle. | The angle of the curtain. At 50 it is vertical. | Turns the direction around, from the edges to the middle for an in transition. |
| Square Explode | This transition will draw the effect starting from the middle of the model and expand outwards with square edges until the model is filled. | No | Starts at the outer edges and fills in towards the middle. |
| Circle Explode | Same as Square Explode, except the shape is circular instead of square. | No | Yes |
| Blinds | This transition is analogous to twisting the wand to open vertical blinds. | The number of blinds. | The direction that the effect will fill in from. |
| Blend | As an in transition it rapidly fills the model with square chunks until the model is full. As an out transition, square chunks of the effect disappear until no pixels are left. | The size of the chunks. | No |
| Slide Checks | A checkerboard type transition, where the effect starts out with a checkerboard mask on the model and then the black portions are filled in from one side. | The size of the pattern. Higher values give smaller checks. | The side that the checks fill in from. |
| Slide Bars | The model is split into horizontal slices. They fill in from opposite sides of the model, interlacing until the model is filled. | The number of slices. How many there can be depends on the height of the model. | No |
| Fold | This transition bends the effect onto itself like a piece of paper. | No | Yes |
| Dissolve | This transition will cause the effect to appear/disappear by adding/removing random pixels. | No | No |
| Circular Swirl | This transition will cause the effect to appear/disappear by emulating an object's rotation. | No | No |
| Bow Tie | This is a wipe transition using a bow tie shape. | The starting location. 50 is the middle. | Flips the direction. |
| Zoom | The effect will start out large and shrink into place. | No | No |
| Doorway | The layer below slides apart like two doors, and the effect grows from a small box to fill the frame. An out transition does this backwards. | No | No |
| Blobs | This transition will cause the effect to appear/disappear by creating random rounded shapes on the frame. | The size and number of the blobs. Higher values give more and smaller blobs. | No |
| Pinwheel | This transition will cause the effect to appear/disappear using blades like a fan. | The number of blades on the pinwheel. | No |
| Star | This is a wipe transition using a star shape. | The number of points of the star: 30 for four, 40 for five, 50 for six, etc. | Yes |
| Swap | The effect and the layer below change places, one behind the other. | No | No |
| Shatter | As an out transition the effect breaks into pieces that fly apart. As an in transition the pieces come together. | No | No |
| Circles | As an out transition, circles in a grid grow until they cover the effect. As an in transition they shrink until the effect fills the model. | The number of circles across the model, from 2 to 8. | No |

If an effect has a transition applied, a green bar will appear for an in transition and a red bar for an out transition. If the in and out transitions overlap, the overlap area will appear yellow.

![Effect in the grid with a green and a red transition bar](<../../../.gitbook/assets/sequencer-transition-bars.png>)

You can also drag the length of a transition in the grid. See [Fade In and Fade Out](../changing-an-effect/README.md#fade-in-and-fade-out).

## Mix Slider

This slider (0 to 100, default 0) adjusts the level of each effect in the combined output of the effects. You can use this to just put a hint (or more) of one effect on another. With **Normal** it fades Effect 1 away. With the mask, unmask, reveal and layered methods it sets how bright a pixel must be to count as lit.

![Mix slider boxed](<../../../.gitbook/assets/sequencer-layer-blending-mix.png>)

## Canvas

![Canvas check box and Layers button boxed](<../../../.gitbook/assets/sequencer-layer-blending-canvas.png>)

Canvas Mode is a special render mode that only works with specific effects. The default render mode in xLights will draw the effects on a blank buffer for each layer. Canvas Mode allows an effect to draw on a previous layer without "blanking it" out. This is used by effects like the [Adjust](../../../effects/off/adjust.md), [Kaleidoscope](../../../effects/off/kaleidoscope.md) and [Warp](../../../effects/off/warp.md) effects that manipulate data from the underlying layers.

### Canvas Layer

Tick **Canvas** and click **Layers ...** to choose which layers the effect draws on. At the start all the layers below are ticked.

![Layers button boxed](<../../../.gitbook/assets/sequencer-canvas-layers-button.png>)

![Canvas Layers window with all layers ticked](<../../../.gitbook/assets/sequencer-canvas-layers-window.png>)

At least one layer must be ticked. **All** and **None** tick or clear the whole list. **With Effects** ticks only the layers that have an effect at the same time as this one. If [Allow Blending Between Models](../../chapter-five-menus/file/sequence-settings.md#allow-blending-between-models) is on for the sequence, the list ends with **Model Blending**. It stands for what other rows, such as a group, have already put on this model. It is not ticked at the start.

{% hint style="info" %}
**iPad:** Tap **Layers…** on the **Blending** tab. The iPad has **Select All** and **Select None**, but no **With Effects**.
{% endhint %}
