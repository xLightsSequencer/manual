# Rendering

Rendering is the step in which xLights works out the color of every light for every frame of the sequence.

### When rendering happens

* When you add or change an effect, xLights renders that part of the sequence by itself, in the background.
* Tick **Suspend Render** at the bottom left of the grid to stop this while you make many changes. See [Sequencer](sequencer.md#suspend-render).
* Press **Esc** to cancel a render that is running.
* [Render All](render-all.md) renders the whole sequence again.

All platforms, the iPad included, use the same render engine.

### Render Buffer

xLights draws each effect onto a render buffer. For each Model/Group/Submodel, xLights creates a rectangular grid to render effects on to. The size of the buffer depends on the model type and settings. A Mega Tree of 16 strands by 40 pixels will have a 16x40 render buffer. The picture shows it lying on its side.

<figure><img src="../../.gitbook/assets/image (6).png" alt="Render buffer drawn as a grid of pixels, 40 wide and 16 high"><figcaption></figcaption></figure>

The Effect is overlaid onto the render buffer to calculate the color data of the individual pixels or lights.

<figure><img src="../../.gitbook/assets/render1.gif" alt="An effect moving over the render buffer of a matrix"><figcaption><p>Matrix Render Buffer</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/render.gif" alt="An effect moving over the render buffer of a custom model"><figcaption><p>Custom Model Render Buffer</p></figcaption></figure>

### Group Render Buffer

A new group uses **Minimal Grid**. It draws a 2D grid over the models in the group and attempts to put each pixel in its own box, up to the **Max Grid Size** of the group (10 to 4000, default 400, so 400x400).

<figure><img src="../../.gitbook/assets/sequencer-group-render-buffer.png" alt="A grid drawn over all the models of a group, with the pixels falling in its boxes"><figcaption></figcaption></figure>

Minimal Grid is one of several ways to lay out the models of a group in the buffer. Others put the models side by side (**Horizontal Stack**, **Vertical Stack**), on top of each other (**Overlay - Centered**, **Overlay - Scaled**), or give each model its own copy of the effect (**Per Model Default**). Set **Default Layout Mode** and **Max Grid Size** for the group on the Layout tab, or choose another **Render Style** for a single effect in [Layer Settings](layers/layer-settings.md).

{% content-ref url="../chapter-four-tabs/model-groups.md" %}
[model-groups.md](../chapter-four-tabs/model-groups.md)
{% endcontent-ref %}

### Model Rendering Low Level Model

<div data-full-width="true"><figure><img src="../../.gitbook/assets/xLights Rendering.pptx.png" alt="Flow of low level model rendering, from the effect settings to the channel data"><figcaption><p>Credit: Keith Westley</p></figcaption></figure></div>
