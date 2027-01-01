# Adjust

![Adjust effect icon](<../../.gitbook/assets/effect-adjust-icon.png>)

![Adjust effect in the sequencer grid](<../../.gitbook/assets/effect-adjust-grid.png>)

![Settings of the Adjust effect with Set Range selected](<../../.gitbook/assets/effect-adjust-settings.png>)

The Adjust effect changes the channel values that the layers below it have already made. It has no colors of its own. Use it for example to correct the values of a DMX fixture, such as a pan or tilt channel that is a few steps off.

Place it on a layer above the effects you want to change.

{% hint style="info" %}
Adjust needs **Canvas**, which gives it access to the layers below. xLights ticks **Canvas** in the [**Layer Blending**](../../chapters/chapter-four-sequencer/layers/layer-blending.md#canvas) window when you add the effect. If the effect does nothing, check that it is still ticked.
{% endhint %}

| **Options/Setting** | **Description** |
| ------------------- | --------------- |
| **Adjustment** | How the values are changed (default **None**). See the table below. |
| **Value boxes** | One or two numbers for the adjustment. Their names change with the adjustment, and a box the adjustment doesn't use is named **Unused:**. |
| **Nth Channel** | Changes only every Nth channel (1 to 32, default 1). With 3 on an RGB model, only one color channel of each pixel is changed. |
| **Starting At** | The first channel to change (1 to 100, default 1). |
| **Count** | How many channels to change (0 to 10000, default 0). 0 changes all of them. |

| Adjustment | What it does |
| ---------- | ------------ |
| **None** | Changes nothing. |
| **Adjust By Value** | Adds a number (-255 to 255) to each value. A negative number lowers the values. |
| **Adjust By Percentage** | Raises or lowers each value by a percentage of itself (-100 to 25500). 100 doubles the values, -50 halves them. |
| **Set Minimum** | Raises lower values to the minimum (0 to 255). |
| **Set Maximum** | Lowers higher values to the maximum (0 to 255). |
| **Set Range** | Keeps all values between the minimum and the maximum. |
| **Shift With Wrap By Value** | Adds a number (-255 to 255). A value that goes past 255 continues from 0, and the other way round. |
| **Prevent Range** | Keeps values out of a range. A value between the minimum and the maximum moves to the nearest end of the range. |
| **Reverse** | Turns the values around: 0 becomes 255 and 255 becomes 0. |

Except for **Shift With Wrap By Value**, a result below 0 becomes 0 and a result above 255 becomes 255.

{% hint style="info" %}
**iPad:** The value boxes always go from -255 to 255, so **Adjust By Percentage** can't be set higher than 255.
{% endhint %}
