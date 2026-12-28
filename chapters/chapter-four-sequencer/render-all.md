# Render All

## Render All

![Render All button, a paint palette](<../../.gitbook/assets/sequencer-render-all-button.png>)

The **Render All** function is used to force a render of all effects, whether they were created within xLights, imported via the Import Effects function or imported as a Data layer.

{% tabs %}
{% tab title="Windows" %}
Click **Render All** on the Main toolbar. Press **Esc** to cancel.
{% endtab %}

{% tab title="Mac" %}
Click **Render All** on the Main toolbar. Press **Esc** to cancel.
{% endtab %}

{% tab title="iPad" %}
Tap the paint palette in the toolbar, or press **Cmd+R**. Touch and hold it to see the progress of each model.
{% endtab %}

{% tab title="Linux" %}
Click **Render All** on the Main toolbar. Press **Esc** to cancel.
{% endtab %}
{% endtabs %}

### When you need it

xLights renders your changes while you work, so you don't need Render All after each edit. Use it:

* after you have worked with [Suspend Render](sequencer.md#suspend-render) on
* after you have changed the layout, so that the sequence fits the new models
* when the previews don't show what you expect

To render every time you save, tick **Render on Save** in [Preferences > Sequences](../chapter-five-menus/file/settings/sequences.md). It is off by default on the desktop.

{% hint style="info" %}
**iPad:** **Render on Save** means something else here. It is on by default and also writes the FSEQ playback file when you save, from what has been rendered.
{% endhint %}

To render many sequences at once, use [Tools > Batch Render](../chapter-five-menus/tools/README.md#batch-render).

### Rendering order

Data layers render from the bottom to the top. Therefore what is on the top layer will be done last – much like painting – the last brush strokes are on the top.

![Models render from the top of the list down, model layers and data layers from the bottom up](<../../.gitbook/assets/xlights render order.jpg>)

Model layers also render from the bottom to the top. Therefore the bottom layer will be rendered first, then the layer above it and so on until the top layer is rendered last.

However, the models themselves render top to bottom based on how they are laid out in the Master View of the sequence. So the top model is rendered first, then the next lower model until the last model is reached.

This is important to keep in mind when you have multiple models or model groups mapped to the same channels, such as a whole house model group and regular models.

{% hint style="success" %}
You can change the order of data layers by moving them up or down. You can similarly change the order of layers within a model. And you can also change the order of models in the Master View.
{% endhint %}

{% hint style="success" %}
Always put your large groups at the top. To view your rendering order, choose **Master View**: it renders top to bottom. Change the order there by dragging the rows, or in the [Display Elements](views.md) window. Use other views for sequencing. They are for display purposes only and don't affect the rendering order.
{% endhint %}
