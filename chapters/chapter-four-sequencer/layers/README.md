# Layers

## Layers

![Model Matrix opened to show its layers, with effects on two of them](<../../../.gitbook/assets/sequencer-layers-matrix.png>)

Layering effects gives you the ability to create unlimited stunning effects that could not be created without layers.

There is no fixed limit to the number of layers on a model. Each layer can be blended with the layer below it, for thousands of possible combinations within a single timing cell.

Layers on a model are like layers on a cake. Each layer adds a bit to the effect produced at the end. Much like layering your popcorn with butter or salt. It's easy to think of each layer as being additive like a food recipe, but you can also use layers to be subtractive, using layer masks to reveal only a portion of a layer. See [Layer Blending](layer-blending.md) for the different layer blending options.

Think of a color wash in red, with a layer of snowflakes. Normally you would picture a red model with white snowflakes. You could change the layer masking so that the model was black and showed red on the snowflakes. Some effects like Morph can be applied to only a portion of a model, so using layers you can get multiple morphs on a Mega Tree that look like interleaving fingers for example.

Combining two spirals in opposing directions on a mega tree also can create stunning effects.

### Adding Layers

To add layers to a model, right-click the model name in the sequencer and choose **Insert Layer Above** or **Insert Layer Below** (the current layer). **Insert Multiple Layers Below** asks how many layers to add (1 to 100).

![Row name menu with the three Insert Layer commands boxed](<../../../.gitbook/assets/sequencer-layers-insert-menu.png>)

The keys are **Ctrl+Shift+I** for a layer above and **Ctrl+Shift+A** for a layer below (**Cmd+Shift+I** and **Cmd+Shift+A** on a Mac).

{% hint style="info" %}
**iPad:** Press and hold the row name. The menu has **Insert Layer Above**, **Insert Layer Below**, **Insert Multiple Layers Below…**, **Rename Layer**, **Delete Layer** and **Delete Layers…**. With a keyboard, use **Shift+I** and **Shift+A** to add a layer above or below. **Shift+X** opens or closes the layers.
{% endhint %}

### Layers on Strands

Layers can also be added at the Strand level.

The Poly Line model defines each segment as a Strand and the layer functionality can then be applied separately to each strand.

To add layers at the strand level, hold **Shift** and double-click the model name in the sequencer to display the strand names. You can also right-click the model name and choose **Toggle Strands**. Then right-click on the strand name and choose **Insert Layer Above** or **Insert Layer Below** the selected strand.

![Menu of a Poly Line strand with Insert Layer Above highlighted](<../../../.gitbook/assets/sequencer-layers-strand-menu.png>)

The strands blend onto the model level effects.

{% hint style="info" %}
**iPad:** Press and hold the model name and choose **Show Strands/Submodels**.
{% endhint %}

### Deleting and Naming Layers

Right-click the name of the row for these commands:

| Option | Description |
| --- | --- |
| Delete Layer | Deletes this layer. If it has effects, xLights asks first. |
| Delete Multiple Layers | Asks how many layers to delete. |
| Delete Unused Layers | Deletes the layers of this model that have no effects. |
| Edit Layer Name | Gives the layer a name, which is shown in the row name. |

{% hint style="info" %}
**Ctrl+Shift+X** (**Cmd+Shift+X** on a Mac) opens or closes the layers of the selected row. The **Collapse All Layers** option collapses the expanded effect layers of all the models back down to a single row. It also collapses any expanded timing tracks at the same time, tidying up the row names in one step.
{% endhint %}
