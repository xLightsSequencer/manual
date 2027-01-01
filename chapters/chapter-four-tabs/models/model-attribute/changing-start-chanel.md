# Setting Start Channels

These settings are below the model list on the Layout tab, when a model is selected.

{% hint style="info" %}
**iPad:** Open **Tools > Edit Layout…**, tap the model and open **Model** in its settings for the controller, start channel and model chain, and **Controller Connection** for the port and protocol.
{% endhint %}

## Automatic Start Channels

If **Auto Layout Models** is ticked for a controller on the **Controllers** page of the Layout tab, xLights will automatically calculate the start and end channels of its models based on the controller settings. This is the preferred way.

![Auto Layout Models in the settings of a controller](<../../../../.gitbook/assets/controllers-auto-layout-models.png>)

First set the **Controller** the model will be connecting to.

![Controller row of a model](<../../../../.gitbook/assets/layout-start-controller-row.png>)

Then set the controller **Port** and the **Protocol** of the lights, under **Controller Connection**.

![Port and Protocol under Controller Connection](<../../../../.gitbook/assets/layout-start-port-protocol.png>)

If assigning multiple models to one controller port you must set the **Model Chain** to determine the order of the models on the controller output. Click the **...** button and choose the model it connects after. **Nothing (first on the port)** makes it the first. Only models on the same controller port, with the same protocol and smart remote, are listed.

![Model Chain row of a model that follows another](<../../../../.gitbook/assets/layout-start-model-chain-row.png>)

{% hint style="info" %}
You can also do this by dragging models onto the ports in the Visualizer of the controller, or by right-clicking the model on the layout and choosing **Wire to Closest Controller with Open Port**.
{% endhint %}

<a id="manually-changing-start-chanel"></a>

## Manually **Changing Start Channel**

First change the **Controller** dropdown to **Use Start Channel** in the model settings.

![Controller set to Use Start Channel, with the start channel below](<../../../../.gitbook/assets/layout-model-use-start-channel.png>)

Click within the **Start Channel** cell and then click on the **...** button to open up the **Start Channel** window. &#x20;

![Start Channel row with its ... button](<../../../../.gitbook/assets/layout-start-channel-edit-button.png>)

![Start Channel window counting from channel 1 of the show](<../../../../.gitbook/assets/layout-start-channel-dialog-channel-1.png>)

**Count from** determines how the start address is calculated. **Channel** is then counted from there. The window shows a warning in red if the choice does not work, for example when the controller has fewer channels.

| Count from                       | How the start channel is found                                                                                         |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Channel 1 of the show**        | **Channel** is the absolute channel number. Channels are counted over all controllers, in order.                        |
| **The start of a controller**    | Counted from the first channel of the controller you choose.                                                           |
| **The start of a universe**      | Counted from the first channel of the universe you choose.                                                             |
| **The end of another model**     | Channel 1 is the first channel after the model you choose.                                                             |
| **The start of another model**   | Channel 1 is the first channel of the model you choose, so both models use the same lights.                            |

If you have one controller set up on the **Controllers** page of the Layout tab with universes 10 through 14, all with 510 channels, a model set to **Channel** 1 of universe 11 starts at absolute channel 511 in the FSEQ (the first channel of universe 11).

The IP address **Any** indicates that the universe is not specific to an IP address and therefore xLights searches for the universe number. (This is the recommended setting to use.)

You can specify a specific IP address if you wish - in the unusual event that you have the same universes on different controllers on different IP addresses.  &#x20;

**The start of a controller** uses the controller name, so the model stays right if the channels of the controller change. This option works well for P5 or P10 panels running off an FPP controller.

Counting from another model works well if your models are reasonably static, as the channel numbers are automatically calculated. **List only models in this preview** shortens the list of models. If, however, you delete models then it can break the chain.

{% hint style="info" %}
**iPad:** The **Start Channel** screen has the same choices under **Mode**: **Channel #**, **Universe**, **From Model** (after the end of a model), **Start Of Model** and **Controller**.
{% endhint %}

{% hint style="info" %}
If start channels are wrong or overlap, right-click the model list and choose **Make All Start Channels Valid** or **Make All Start Channels Not Overlapping**. On the iPad, hold your finger on a model in the **Models** list.
{% endhint %}
