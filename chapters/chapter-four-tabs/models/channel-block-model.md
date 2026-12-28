# Channel Block Model

## Channel Block Model

The Channel Block can be used to define a block of up to 128 channels. It can be used to 'model' generic channels for AC lights, relays, smoke machines, etc.

To add one, click the **Channel Block** button above the preview on the Layout tab, then drag in the preview. **Esc** cancels. A new block has 16 channels, all white.

{% hint style="info" %}
**iPad:** open **Tools > Edit Layout...**, tap the **+** button, choose **Channel Block** and tap where the model goes. Only **# Channels** can be set on the iPad. Set the channel colors on a computer, and keep to 128 channels or fewer: the iPad lets you enter up to 1000, the desktop only 128.
{% endhint %}

![A Channel Block with 16 channels in the Layout preview](<../../../.gitbook/assets/layout-channel-block-preview.png>)

### # Channels

Number(#) of Channels defines the size of the channel block. These individual channels can then be used to control specific channels on a device or controller.

### Channel Color

Channel Color determines what color in the sequencer will "activate" this channel block channel. If set to 'White', use white in your effects to turn the channel on, and gray for a lower value. If set to 'Red', use red. You can pick any color. A channel responds to effects of its own color and to white, and the darker the effect, the lower the channel value. Other colors leave it off: a green effect, for example, does nothing on a red or a white channel. Red is an exception: it also turns on a white channel.

![Channel Block settings with 16 channels, each with its own color row](<../../../.gitbook/assets/layout-channel-block-settings.png>)

## Model Settings

| **Options/Setting** | **Description** |
| --- | --- |
| **# Channels** | Number of channels in the channel block, defining its size (1 to 128, default 16). Each channel can then be used to control a specific channel on a device or controller. |
| **Indiv Colors** | Group header for the per-channel color settings below (read-only). |
| **ChannelColor1**, **ChannelColor2**, ... | Sets the color that "activates" each individual channel in the block (default white). One color row is shown per channel. |

The rows below these are the same for every model. See [Model Settings](model-attribute/README.md). Under **String Properties**, the **String Type** and **Color** rows are gray because the channel block sets them itself. On the desktop there is no Wiring View for this model, and it can't be exported as a custom model.
