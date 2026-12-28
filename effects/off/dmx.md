# DMX

![Icon](<../../.gitbook/assets/image (994).png>)

![Sequencer Grid](<../../.gitbook/assets/image (405).png>)

<div data-full-width="true"><figure><img src="../../.gitbook/assets/effect-dmx-settings.png" alt="Settings of the DMX effect with the Channels 1-16 tab open" width="461"><figcaption></figcaption></figure></div>

The DMX effect is used to output a value between 0-255 to each channel of a model. Channel 1 in the DMX effect corresponds to the first channel of the model and up to 48 channels can be controlled.

It is meant for [DMX models](../../chapters/chapter-four-tabs/models/dmx-model.md), but it works on any model. As an example, a Single Line model of 5 RGB nodes has 15 channels.

For moving heads, the [Moving Head](moving-head.md) effect is usually easier. It lets you work with positions and colors instead of channel values.

| **Option/Settings** | Description |
| ------------------- | ----------- |
| **Channels 1-16** | Select the tab to control Channels 1-16. |
| **Channels 17-32** | Select the tab to control Channels 17-32. |
| **Channels 33-48** | Select the tab to control Channels 33-48. |
| **Channel value** | <p>The DMX value for the channel (0 to 255, default 0). The channels are counted from the start channel of the model. So if the model for a DMX device starts at channel 450, then channel 3 controls channel 452.</p><p>Has a value curve. Use the Ramp curve to move from one value to another during the effect.</p> |
| **Inv** | Turns the value around: 0 is sent as 255 and 255 as 0. |
| **Remap Channels** | Moves the values from one channel to another. See [Remap DMX Channels](#remap-dmx-channels). |
| **Save As State** | Saves the current values as a state of the model. xLights asks for a name. It can't be used while a channel has a value curve. |
| **Load From State** | Loads the values from a state of the model. |

If the model has names for its channels, such as Pan or Dimmer, the tabs show those names. For a group they are the names of the first model in the group. Channels the model doesn't have are gray.

On fixtures such as light bars, servos, and flame, smoke or snow machines, an effect can set only the lights or only the other channels. See [DMX Channels](../../chapters/chapter-four-sequencer/layers/layer-blending.md#dmx-channels).

{% hint style="success" %}
To move the pan or tilt of a head, make the effect as long as the movement should take, for example 10 seconds. Then click the value curve button of the pan or tilt channel and choose **Ramp**. The head moves from the start value to the end value during those 10 seconds.
{% endhint %}

### DMX Values as a State

**Save As State** makes a state of the type **Single Nodes** with **Force Custom Colors** ticked. The colors of the state hold the DMX values. Use letters, digits, - and _ in the name, without spaces. xLights changes capital letters to small ones and leaves out most other characters. You can use the state with **Load From State**, or with the [State](state.md) effect.

**Load From State** lists all the states of the model, but it can only load states of this kind.

### Remap DMX Channels

Remapping DMX Channels allows for channel data to be "swapped" or moved on a DMX Effect. This can be used if the DMX data from an imported model uses different channels. The data can be offset or scaled to fix issues with direction and rotational differences.

<div data-full-width="true"><figure><img src="../../.gitbook/assets/effect-dmx-remap-channels.png" alt="Remap DMX Channels window with a row for each channel"><figcaption></figcaption></figure></div>

| Column | Description |
| ------ | ----------- |
| **Map from** | The channel the value comes from. |
| **Map to** | The channel the value goes to. |
| **Scale** | The value is multiplied by this number (default 1.00). |
| **Offset** | This number is added after scaling (default 0). |
| **Invert** | What happens to **Inv** of the new channel: **Copy** takes it from the old channel, **Check** ticks it and **Uncheck** clears it. |

**Save...** stores the mapping in a file, and **Load...** opens it again, so you can use the same mapping for other effects.

To remap several DMX effects at once, select them, right-click **Remap Channels** and select **Bulk Edit**.

{% hint style="info" %}
DMX Scaling Video\
\
[https://youtu.be/tbT8DxhRag0](https://youtu.be/tbT8DxhRag0)
{% endhint %}

{% hint style="info" %}
**iPad:** The channels are in three groups that you can open and close. The rows are named **Ch 1**, **Ch 2** and so on, without the channel names of the model. The **Remap** button opens a menu: **Shift +1**, **Shift -1**, **Reverse**, **Invert All**, **Double**, **Half** and **Custom Mapping…**. With a custom mapping you choose the source for each channel, but there is no scale or offset and you can't load or save the mapping. For that, use the desktop app. The buttons for states are named **Save State** and **Load State**. The iPad says that a saved state is only for this session, but it does save it in the show folder.
{% endhint %}
