# Layer Settings

## Layer Settings

![The Layer Settings window](<../../../.gitbook/assets/sequencer-layer-settings-panel.png>)

The **Layer Settings** window sets how an effect is laid out on the model. It can be opened by clicking its icon in the toolbar, with **Ctrl+F3** (**Cmd+F3** on a Mac), or with **View > Windows > Layer Settings**.

![Layer Settings button on the windows toolbar](<../../../.gitbook/assets/sequencer-layer-settings-button.png>)

{% hint style="info" %}
**iPad:** Select an effect and tap the **Buffer** tab on the right. It has the buffer and the Roto-Zoom settings under each other.
{% endhint %}

#### Reset panel when changing effects

![Reset panel when changing effects check box boxed](<../../../.gitbook/assets/sequencer-layer-settings-reset.png>)

This will reset the Layer Settings window back to default every time you select or create a new effect. Checked is the recommended setting for most users.

## Buffer

![Buffer tab boxed](<../../../.gitbook/assets/sequencer-layer-settings-buffer-tab.png>)

#### Render Style

This attribute controls how the buffer is laid out for a model or model group when the effect is rendered. Every model has a ‘Default’ buffer which can be viewed by opening the model's node layout in the Layout Tab.

![Render Style list for an Arches model](<../../../.gitbook/assets/sequencer-render-style-arches.png>)

For example, for Arches – the default buffer treats each arch as a single line and stacks the arches on top of each other. For a Star model, the default is a square grid that causes effects to chase across the face of a star.

Additional options are available to change the buffer representation for the model or group. The list of values that are selectable are dynamic depending on the type of model.

![Render Style list for a model group](<../../../.gitbook/assets/sequencer-render-style-group.png>)

Most models have **Default**, **Per Preview**, **Single Line** and **As Pixel**. For model groups, additional render styles are available:

| Render Style | Description |
| --- | --- |
| Default | Uses the default buffer for a model or submodel. For a model group it uses the style that is set for the group in the Layout Tab. |
| Per Preview | This will render the way the model has been laid out in the preview. |
| Single Line | Places all the strings/strands end to end and renders the effect on the resulting one pixel high line. |
| As Pixel | Treats all the model nodes as one pixel. |
| Horizontal Stack | Places each model next to each other horizontally in a single row that is aligned to the bottom. |
| Vertical Stack | Places each model on top of each other vertically in a single column, aligned to the left side. |
| Horizontal Stack - Scaled | Places each model next to each other horizontally in a single row, and scales each model's buffer size to be the same. |
| Vertical Stack - Scaled | Places each model on top of each other vertically in a single column, and scales each model's buffer size to be the same. |
| Horizontal Per Model | Each model's nodes are set up as a single row in the buffer horizontally and then each model is stacked vertically. |
| Vertical Per Model | Each model's nodes are set up as a single column in the buffer vertically and then each model is placed horizontally next to each other. |
| Horizontal Per Model/Strand | Each model's strands are set up as a single row in the buffer horizontally and then each model is stacked vertically. |
| Vertical Per Model/Strand | Each model's strands are set up as a single column in the buffer vertically and then each model is placed horizontally next to each other. |
| Overlay - Centered | Models are "set" on top of each other and the buffers are centered. |
| Overlay - Scaled | Models are "set" on top of each other and the buffer sizes are scaled to be the same. |
| Single Line Model As A Pixel | Each model is represented as a single pixel, and these pixels are placed in a single line. |
| Default Model As A Pixel | Each model is represented as a single pixel, at the place the model has in the preview. |
| Per Model Default | Renders the effect on each individual model using the model's default buffer. |
| Per Model Per Preview | Renders the effect on each individual model using **Per Preview**. |
| Per Model Single Line | Renders the effect on each individual model using **Single Line**. |
| Per Model Default Deep | Like **Per Model Default**, but if the group contains other groups, the effect is rendered on each model inside those groups as well. |
| Per Model Vertical Per Strand | Renders the effect on each individual model using **Vertical Per Strand**. |
| Per Model Horizontal Per Strand | Renders the effect on each individual model using **Horizontal Per Strand**. |

Some kinds of models have styles of their own:

| Model | Extra render styles |
| --- | --- |
| Poly Line | Line Segments |
| Star | Layer Star |
| SubModel | Vertical Per Strand, Horizontal Per Strand |
| Custom and Cube | Styles that place the layers of the model next to each other (**Stacked … Horizontally**), above each other (**Stacked … Vertically**) or on top of each other (**Overlaid …**), for the X, Y or Z axis. **Unique X and Y …** gives every pixel of the model its own place |
| Cube | Left Side, Right Side, Front Side, Top Side, Back Side, Bottom Side |
| Servo | Per Servo |
| Cold Spark, Flame, CO2 Jet, Smoke, Snow, Bubble and Fountain | Per Head |
| DMX light bar | DMX Channels |

#### Buffer Stagger

This only works on a model group with the render style **Horizontal Stack** or **Vertical Stack** (-100 to 0, default 0). It shifts each model by this number of pixels against the model before it: up or down in a **Horizontal Stack**, and sideways in a **Vertical Stack**. The effect then moves over the models in steps.

#### Camera

When using the **Per Preview** or **Per Model Per Preview** render style, this drop-down allows the user to select which viewpoint to use. **2D** is the default. The others are the 3D cameras you saved in the Layout Tab. For a group, the default camera of the group is chosen.

![Camera list with 2D and two saved cameras](<../../../.gitbook/assets/sequencer-buffer-camera.png>)

#### Transformation

The transformation attributes can be used to rotate the effect clockwise or counterclockwise (90 or 180 degrees), to flip it either horizontally or vertically, or to rotate and flip it.

![Transformation list](<../../../.gitbook/assets/sequencer-buffer-transformation.png>)

{% hint style="info" %}
While some effects have settings to do similar things this is now the standard way to flip or rotate an effect.
{% endhint %}

#### Blur

This attribute will cause the effect to ‘blur’ i.e. the colors become less distinct (hazy) and the edges of two colors will fade into each other i.e. will not have sharp edges. The level of haziness goes from 1 (no blur, the default) to 15. Use the slider, or adjust it over time by clicking on the Value Curve icon.

![Blur row boxed](<../../../.gitbook/assets/sequencer-buffer-blur.png>)

#### Persistent

The Persistent option when enabled does not clear the display buffer before rendering each frame. The result is the previous frame remains until overwritten by a subsequent frame. For example, drop the Ripple or Fan effect on a model, select the layer method **Effect 1** in the [Layer Blending](layer-blending.md) window, then toggle Persistent on/off. You will see a huge difference. Doing the same for a “Chase” effect also results in a very different look.

![Persistent check box boxed](<../../../.gitbook/assets/sequencer-buffer-persistent.png>)

The term came from high persistence scopes where each trace just kept layering on top of previous traces.

#### Sub Buffer Selection

The Sub Buffer selection can be used to limit the area that an effect is active. This basically redefines the size of the model/group (on a per effect basis). This option is different than masking, because the entire effect is rendered based on this new model size, whereas a mask covers up what you specify.

![Sub buffer box with its right-click menu](<../../../.gitbook/assets/sequencer-sub-buffer-menu.png>)

So if you only want the effect to be on the top half of the model or group, bring the bottom part of the dotted yellow line to the middle of the black box. The ‘handles’ of the yellow box are in the corners. Double-clicking will reset the box to the full size.

As an example, drop the Fire effect on a Model Group covering your ‘whole house’.

Then adjust the yellow dotted lines of the box inwards and look at the effect it has on your house preview. You can limit the effect to say the left side of your house, with another similar one of a different color on the right side of the house applied on another layer.

Right-click the black box for these commands:

| Option | Description |
| --- | --- |
| Full Buffer | Goes back to the full size. |
| Halves, thirds and quarters | Set the box to that part of the model, for example **Left Half**, **Top Third** or **Bottom Right**. |
| Oversize | Makes the box larger than the model on all sides (-100 to 200). |
| Edit | Opens the **Sub-Buffer** window, where you can type the numbers. |
| Apply to selected effects | Gives this box to all the selected effects. |

In the **Sub-Buffer** window all values are in percent, measured from the bottom left corner of the model. Each has a value curve.

| Option | Description |
| --- | --- |
| Preset | Your saved boxes. **Save As...** saves this one under a name, and **Delete** deletes the chosen one. |
| Top | The top edge of the box (1 to 200, default 100). |
| Bottom | The bottom edge of the box (-100 to 99, default 0). |
| Left | The left edge of the box (-100 to 99, default 0). |
| Right | The right edge of the box (1 to 200, default 100). |
| Move right | Moves the whole box to the right, or to the left if negative (-100 to 100, default 0). |
| Move up | Moves the whole box up, or down if negative (-100 to 100, default 0). |

{% hint style="info" %}
The handles of the box appear red when a value curve is in use. The box can't be dragged then. Right-click it and choose **Edit** to change it.
{% endhint %}

{% hint style="info" %}
**iPad:** Drag the corners of the box under **Sub-Buffer**, or drag inside the box to move it. The **Preset** menu has the full size, the halves, the left, middle and right thirds, and the quarters. It has no **Oversize**.
{% endhint %}

## Roto-Zoom

The Roto-Zoom functionality enables the effect to be rotated as well as have aspects of the effect zoomed.

![Roto-Zoom tab](<../../../.gitbook/assets/sequencer-roto-zoom-tab.png>)

| Option | Description |
| --- | --- |
| Preset | Sets the sliders and value curves below for you. The effect can be continuously rotated clockwise or counterclockwise, made to explode outwards, collapse inwards, shake etc. |
| Z Rotation | Turns the effect in the plane of the model, like the hand of a clock (0 to 100, default 0). 100 is a full turn. Has a value curve. |
| Z Rotations | The number of turns during the effect (0 to 20, default 0). Has a value curve. |
| Z Pivot Point X, Z Pivot Point Y | The point that the effect turns around, in percent (0 to 100, default 50). Has a value curve. |
| Zoom | The size of the effect (0 to 3, default 1). For a Text effect, a higher value makes the text larger. Has a value curve. |
| Zoom Quality | Higher values make a zoomed effect smoother (1 to 10, default 1). |
| X Rotation | Tips the effect around a horizontal line (0 to 360 degrees, default 0). Has a value curve. |
| X Pivot Point | The place of that line, in percent (0 to 100, default 50). Has a value curve. |
| Y Rotation | Turns the effect around a vertical line (0 to 360 degrees, default 0). Has a value curve. |
| Y Pivot Point | The place of that line, in percent (0 to 100, default 50). Has a value curve. |
| Application Order | Which order to apply the rotations in (default X-Y-Z). |

The presets are **1 Rev CW**, **1 Rev CCW**, **Explode**, **Collapse**, **Explode + Spin CW**, **Shake** and **Spin CW Accelerate**. After you choose one the list goes blank again. You can then still change every slider and value curve.

{% hint style="success" %}
Select the Preset of **None - Reset** to reset the settings before trying another combination or if the rotation / zoom settings appear to be different to what is expected.
{% endhint %}
