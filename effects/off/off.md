# Off

![Icon](<../../.gitbook/assets/image (996).png>)

![Sequencer Grid](<../../.gitbook/assets/image (869).png>)

![Settings of the Off effect](<../../.gitbook/assets/effect-off-settings.png>)

The Off effect simply turns every pixel off on the model/group that it is placed on.

This effect can be used in between other effects, to create a situation of a few seconds of “all lights off”, followed by effects coming on suddenly.

It can also be used on layers to adjust when an effect on another layer comes on and goes off.

Prerequisite information: Colors & timing speed are ignored.

| **Option/Settings** | **Description** |
| ------------------- | --------------- |
| **Style** | What the effect does with the pixels (default **Black**). See the table below. |

| Style | What it does |
| ----- | ------------ |
| **Black** | Makes every pixel black. |
| **Transparent** | Changes nothing. The layers below stay visible. |
| **Black -> Transparent** | Makes the black pixels of the layers below transparent. |
| **Transparent -> Black** | Makes the transparent pixels of the layers below black. |

**Black -> Transparent** and **Transparent -> Black** need **Canvas**, so that the effect can work on the layers below. Tick **Canvas** in the [**Layer Blending**](../../chapters/chapter-four-sequencer/layers/layer-blending.md#canvas) window.

{% hint style="info" %}
On a DMX model with a dimmer channel, such as a moving head, Off only turns the dimmer down. Pan, tilt and color keep their values, so the head doesn't move.
{% endhint %}

{% hint style="success" %}
You can use fade in/out with off.
{% endhint %}

{% hint style="success" %}
In some cases, when a controller does not turn off lights at the end of a sequence, place an off effect against an ‘All model’ group to force the lights off.
{% endhint %}
