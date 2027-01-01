# Duplicate

![Duplicate effect icon](<../../.gitbook/assets/effect-duplicate-icon.png>)

![Duplicate effect in the sequencer grid](<../../.gitbook/assets/effect-duplicate-grid.png>)

![Settings of the Duplicate effect with a source model selected](<../../.gitbook/assets/effect-duplicate-settings.png>)

The Duplicate effect shows the effects of another model on this model. It is a live copy: if you change the effects of the source model later, this model changes too.

Each Duplicate effect copies one layer. To reproduce a model with three layers of effects, use three Duplicate effects, each on its own layer.

| **Options/Setting** | **Description** |
| ------------------- | --------------- |
| **Model** | The source model, submodel or strand. The list only has the ones with effects in this sequence. |
| **Layer** | The layer of the source model to copy (default 1). Layer 1 is the top layer. The highest number is the number of layers the source has. |
| **Override duplicated Palette** | Uses the palette colors of this effect instead of those of the source effect (default off). |
| **Override duplicated Color settings** | Uses the other color settings of this effect, such as sparkles and brightness (default off). |
| **Override duplicated Layer Blending settings** | Uses the layer blending and transition settings of this effect (default off). |
| **Override duplicated Layer settings** | Uses the layer settings of this effect, such as rotation and zoom (default off). |
| **Include Submodels** | Also copies the effects on the submodels of the source to the submodels of this model with the same name (default off). |

{% hint style="warning" %}
A Duplicate effect can't copy another Duplicate effect. Choose the model that has the original effects.
{% endhint %}

{% hint style="info" %}
**iPad:** **Model** shows **(none)** until you choose a source. "(missing)" after a name means that this model has no effects in the sequence any more. **Layer** isn't limited to the layers that the source has.
{% endhint %}
