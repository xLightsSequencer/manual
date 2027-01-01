# Ethernet Controller

## Ethernet Controller

![The controller list with an E1.31 controller and two DDP controllers](<../../../.gitbook/assets/controllers-ethernet-list.png>)

Ethernet Controller type is used to define an E1.31, ArtNet or DDP controller, and a few others. The controller will be attached to the computer through the Ethernet or Wi-Fi interface.

![The Controllers page with the Add menu open and Add E1.31/ArtNET/DDP highlighted](<../../../.gitbook/assets/controllers-add-menu.png>)

On the **Controllers** page of the **Layout** tab, click **Add** and choose **Add E1.31/ArtNET/DDP** to add a new Ethernet controller. On the iPad, tap **+** and choose **Ethernet**. Select a row to highlight the controller and change the settings. If the controller is switched on, **Discover** can add it for you, see [Discovery](README.md#discovery).

## Ethernet Controller Settings

![The settings of House Right, a ScottNation PB16 that uses DDP](<../../../.gitbook/assets/controllers-ethernet-settings.png>)

The settings that all controllers have, such as **Name** and **Active**, are described in [Controllers Settings](README.md#controller-settings-grid). The other settings depend on the protocol.

### Multicast

**(E1.31)** When enabled, Multicast will send Ethernet data to all subscribed Ethernet controllers on the network. The IP address is not needed when enabled. xLights then asks for the IP address when you upload to the controller.

![The row Multicast, not ticked](<../../../.gitbook/assets/controllers-multicast.png>)

### IP Address

Sets the IP Address of the Ethernet controller. The host name can also be entered in this field. Give each controller its own address.

### Protocol

If you selected a **Vendor** and **Model/Category**, the list only has the protocols that this controller supports.

| Protocol | Description                                                                                                                                                                                                                                                                                                                                                      |
| -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| E131     | E1.31 (also called Streaming ACN or sACN) is a protocol for sending DMX512 data over Ethernet or Wi-Fi. Channels are grouped into blocks of channels called Universes. Universes can be any size up to 512 channels. A Universe Size of 510 or 512 is supported by most devices. E1.31 is an industry standard and supported by most Ethernet controllers. |
| ArtNet   | ArtNet is a protocol for sending DMX512 data over Ethernet or Wi-Fi. Similar to E1.31, ArtNet groups channels into Universes. ArtNet is supported by most Ethernet based controllers.                                                                                                                                                                               |
| DDP      | Distributed Display Protocol is a high efficiency data protocol. It is more efficient than ArtNet or E1.31. It is not supported by all Ethernet based controllers. Supported on FPP and the capes for it, such as Kulp, and on Falcon V3/V4/V5, HinksPix PRO V3 and EasyLights Pix16, WLED, ESPixelStick, Genius, Baldrick, Dragon 8, VIVID 8, PowerDMX and Minleon.                                                                                           |
| OPC      | Open Pixel Control is a protocol for controlling DIY Pixel Controllers. Used by some DIY Arduino/Raspberry controllers.                                                                                                                                                                                                                                          |
| KINET    | The protocol of Color Kinetics lights. |
| Twinkly  | For Twinkly smart lights on your network. |
| Player Only | For an FPP that only plays sequences and has no lights of its own. No data is sent to it, and it has no channels. |
| ZCPP     | Zero Configuration Pixel Protocol, for older Falcon setups. It is deprecated and will be removed from xLights. Use DDP (preferred) or E1.31 instead. It is only in the list if the controller already uses it, or for some controller models. |

### Force Local IP

If your computer has more than one network connection, for example Wi-Fi and Ethernet, choose the address of the connection that leads to this controller. Leave it empty if you have only one, or if the controller gets its data without it. **Global Force Local IP**, shown when no controller is selected, sets it for all controllers.

### Priority

**(ZCPP/E1.31)** Priority is supported by some controllers and is used to determine which data packet to use if multiple packets are received controlling the same channels (0 to 100, default 100).

### Force source port

**(ArtNet)** Only tick this if your ArtNet device does not react to the data from xLights. Some devices only accept data that comes from the official ArtNet port.

{% hint style="info" %}
**iPad:** This setting is not on the iPad.
{% endhint %}

### Start Universe

**(ArtNet/E1.31)** This sets what is the first universe for the controller to listen for data on. For E1.31 it can be any value from 1 to 64000, for ArtNet from 0 to 32767 (from 1 on the iPad). It is recommended to not overlap universes between controllers.

### Universe Count

**(ArtNet/E1.31)** The number of universes (1 to 1000) sets the number of channels allocated for the controller. This is multiplied by the universe size to get the total channels. If using Auto Size this will be grayed out and set automatically. The **Universes** row below it shows which universes the controller uses.

### Universe Per String

**(ArtNet/E1.31)** The number of channels in each universe will be resized to match the number of channels in each string of a model. This will align the Model's string channels with the universes. This is needed for controllers that don't support 'virtual strings' and require data in a fixed structure. You only see it when **Auto Size** is on and the controller supports it: the HinksPix PRO controllers and the LOR PixieLink.

### **Universe Size**

**(ArtNet/E1.31)** The row is called **Channels per Universe**. It sets the number of channels per universe. A universe can be any size up to 512 channels. Some controllers require a size of 510 or 512. 510 is recommended, and is the default.

If Auto Size is enabled on an E1.31 controller together with a size other than 170, 510 or 512, xLights displays a warning. Auto Size will change the channel count to fit the assigned models, and an unusual universe size combined with Auto Size can produce unexpected channel layouts. Check that you really want this size.

### Individual Sizes

**(ArtNet/E1.31)** When Enabled, this allows the user to manually set each universe size independent of each other. Not recommended.

![Individual Sizes ticked, with five universes of 510 channels](<../../../.gitbook/assets/controllers-individual-sizes.png>)

### Channels Per Packet

**(DDP)** The number of channels sent in each packet, this should be left to the default of 1440.

### Keep Channels Per Packet

**(DDP)** The row is called **Keep Channel Numbers**. If checked absolute channel numbers will be sent, this sends the channel numbers to the controller. If unchecked the first channel sent to the DDP controller will be channel 1. Enabled is the default, and is right for most controllers.

Turn it off for WLED, RGB2Go, Wasatch Pixels and ESPixelStick controllers. They always start at channel 1. xLights does this for you when you choose the **Vendor** and **Model/Category** while **Auto Layout Models** is on, and the row turns red if it is ticked by mistake.

{% hint style="warning" %}
Leave it on for an FPP. Without it, sequences uploaded with FPP Connect do not play correctly.
{% endhint %}

### Channels

**(ZCPP/DDP/Twinkly)** Channels is the total number of channels that the controller is using. If using Auto Size this will be grayed out and set automatically. The maximum is 2,000,000 for DDP, 16,384 for ZCPP and 8,000 for Twinkly.

### Settings of Other Protocols

| Protocol | Option | Description |
| --- | --- | --- |
| Twinkly | **HTTP Port** | The port of the lights on the network (1 to 65535, default 80). |
| OPC | **OPC Channel** | The OPC channel to send to (0 to 255). |
| OPC | **Message Data Size** | The size of each message (1 to 65535). |
| KINET | **Version** | The version of the protocol (1 or 2). |
| KINET | **Start Port** | The first port to send to (0 to 255). |
| KINET | **Port Count** | The number of ports (1 to 1000). |
| KINET | **Channels per Port** | The size of each port (1 to 512). **Individual Sizes** lets you set each port by itself. |

### Rows You Cannot Change

| Row | Description |
| --- | --- |
| **Models** | The models on this controller. |
| **Device ID** | The number a controller gave when it was discovered. With it, **Discover** can recognize the controller again when its IP address has changed. |
| **Managed** | Ticked when xLights can manage the controller. It is not ticked when two controllers have the same IP address. The Visualiser and the uploads then don't work. |
| **Last Input Upload**, **Last Output Upload** | See [Last Input / Output Dates](README.md#last-input-output-dates). |
