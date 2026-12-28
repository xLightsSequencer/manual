# Controllers

## Controllers

{% hint style="info" %}
**You can skip this section if you do not have hardware yet, and do not plan to output data to your lights.**
{% endhint %}

The controllers section defines how the channels are mapped to physical hardware and controllers. It is only used when outputting data to the controllers and can easily be changed at any time.

You do not have to define any controllers when you start, but you will need them defined before you can test any effects on physical lights from within xLights.

Controllers are on the **Layout** tab, on the **Controllers** page of the list on the left, next to **Models** and **Groups**.

{% hint style="info" %}
**iPad:** Choose **Tools > Edit Layout…** and select **Controllers**. The **+** menu above the list has **Ethernet**, **Serial**, **Null**, **Discover…** and **Upload All…**. You can define a serial (USB) controller on the iPad, but the iPad cannot send data to it.
{% endhint %}

### Finding controllers that you already have

If your controller is switched on and in the same network as your computer, click **Discover**. xLights lists the controllers it finds that are not in your show yet and asks if you want to add them. It also offers to correct the name or IP address of a controller that has changed.

### Adding a controller by hand

If you want to define the controller details without the hardware, add a controller yourself. The actual controller settings do not have to be correct, as you can change the details later.

To define an E1.31, ArtNET or DDP controller, click **Add** and then **Add E1.31/ArtNET/DDP**.

![The Controllers page with the Add menu open and Add E1.31/ArtNET/DDP highlighted](<../../.gitbook/assets/quickstart-controllers-add-menu.png>)

{% hint style="info" %}
The same menu has **Add DMX/LOR/DLight/Renard** for controllers on a USB or serial cable, and **Add NULL** for channels that are not sent anywhere.
{% endhint %}

Select the new controller in the list. Its settings are shown below the list.

Set the **Name** of the controller. This can be any value, but make it something specific that is easy to remember for later use.

![The Name row with the text Main Controller](<../../.gitbook/assets/quickstart-controllers-name.png>)

Set the controller **Vendor**, **Model/Category**, and **Variant**. Not all controllers have a variant type; this will be blank for some controllers.

![The rows Vendor, Model/Category and Variant set to a Falcon F16V3](<../../.gitbook/assets/quickstart-controllers-vendor-model-variant.png>)

Check that **Auto Layout Models** is ticked. It is on for new controllers. xLights then places the models on the controller and works out their channels for you.

![The row Auto Layout Models, ticked](<../../.gitbook/assets/quickstart-controllers-auto-layout-models.png>)

Set the controller **IP Address**. If unknown, just use a generic value like "192.168.1.205". Set the **Protocol** to the one your controller supports.

Leave **Auto Size** ticked, as it is for a new controller. xLights then makes the controller as large as your models need, and shows the **Universe Count** and channels in grey.

If you would rather set a fixed size, untick **Auto Size**. For the E131 protocol, set **Start Universe** to 1, **Universe Count** to 20 and **Channels per Universe** to 510, and press Enter:

![Controller settings with IP address, protocol E131, Start Universe 1, Universe Count 20 and 510 Channels per Universe](<../../.gitbook/assets/quickstart-controllers-ip-and-universes.png>)

This will create a basic controller with 20 universes. Each universe will have 510 channels. The start and end channel are automatically calculated and displayed in the **Channels** column of the list. Click **Show All Info** to see every column in a larger window.

{% hint style="info" %}
DDP has no universes. With **DDP** as the **Protocol** the size is a single number, **Channels**.
{% endhint %}

Click on the **Save** button in the bar below the layout preview to save the controller settings. It is red while there are unsaved changes, and it saves the layout and the controllers together. **Ctrl+S** (**Cmd+S** on a Mac) on the **Layout** tab does the same.

![The Controllers page with Main Controller in the list and the red Save button below the preview highlighted](<../../.gitbook/assets/quickstart-controllers-save.png>)

### Other settings

You don't need these to get started:

| Option | Description |
| --- | --- |
| **Description** | A note for yourself |
| **Active** | **Active**, **Inactive** (no data is sent) or **xLights Only** |
| **Full xLights Control** | An upload also clears the ports that xLights does not use |
| **Default Port Brightness**, **Default Port Gamma** | Used for ports where the model does not set its own value |
| **Suppress Duplicate Frames** | Does not send a frame again if nothing has changed |
| **Priority** | For controllers that receive data from more than one source (0 to 100, default 100) |

When no controller is selected, the settings below the list apply to all controllers. Examples are **Controller Sync** and **Global FPP Proxy**.

See [Ethernet Controller](../chapter-four-set-up/lighting-networks/ethernet-controller.md) for every setting.
