# USB Controller

## USB Controller

![The controller list with an OpenDMX controller on COM1 and a Renard controller on COM2](<../../../.gitbook/assets/controllers-serial-list.png>)

USB Controller type is used to define a DMX, Pixelnet-Open, LOR dongle, LOR Optimised, D-Light, Renard, or OpenDMX setup. The USB type can be used for physical serial ports on the computer or "virtual" serial ports using a USB FTDI adapter.

{% hint style="warning" %}
**iPad:** You can add and change these controllers, so a show made on a computer keeps them, but the iPad can't send data through a USB or serial adapter. To play to these lights, use a Windows, Mac or Linux computer, or a serial port on an FPP.
{% endhint %}

![The Add menu with Add DMX/LOR/DLight/Renard highlighted](<../../../.gitbook/assets/controllers-add-menu-serial.png>)

On the **Controllers** page of the **Layout** tab, click **Add** and choose **Add DMX/LOR/DLight/Renard** to add a new USB controller. On the iPad, tap **+** and choose **Serial**. Select a row to highlight the controller and change the settings.

![The controller list with the OpenDMX controller selected](<../../../.gitbook/assets/controllers-serial-list-selected.png>)

## USB Controller Settings

![The settings of an OpenDMX controller on COM1](<../../../.gitbook/assets/controllers-serial-settings.png>)

The settings that all controllers have, such as **Name** and **Active**, are described in [Controllers Settings](README.md#controller-settings-grid).

### Port

Sets the serial port used for the serial device. Each port can be used by one controller only. Select **NotConnected** if the device is not currently attached.

{% tabs %}
{% tab title="Windows" %}

The names are COM1, COM2 and so on. COM1 to COM20 are always in the list, even if nothing is attached. Higher numbers are listed when they exist. Ports from COM10 up are written like `\\.\COM10`. Device Manager, under **Ports (COM & LPT)**, shows which number your adapter has.
{% endtab %}

{% tab title="Mac" %}

The list shows the devices that are attached. The names start with `/dev/cu.`.
{% endtab %}

{% tab title="Linux" %}

The list shows the devices that were found. The names start with `/dev/ttyUSB`, `/dev/ttyACM`, `/dev/ttyS` or `/dev/ttyAMA`. USB adapters are normally ttyUSB or ttyACM.
{% endtab %}
{% endtabs %}

If you open the show on another computer, choose the port again. The port that is saved in the show stays in the list, even if its adapter is not plugged in now. If you plug in an adapter while xLights is open, select another controller and then this one again to see the new port.

### Speed

Sets the speed of the serial device, normally listed as baud-rate or bit-rate. The choices go from 9600 to 1024000. For DMX, OpenDMX, Pixelnet and Pixelnet-Open the speed is fixed and can't be changed.

### Channels

Number of channels of the serial device. For most DMX devices this needs to be 512. The most you can set depends on the protocol:

| Protocol | Most channels |
| --- | --- |
| DMX | 4800 |
| OpenDMX | 512 |
| Pixelnet, Pixelnet-Open | 4096 |
| LOR, D-Light | 3840 |
| Renard | 1015 |
| Generic Serial | 8192 |

If you select a **Vendor** and **Model/Category**, the limit of that controller can be lower. LOR Optimised has no **Channels** row. You set the channels for each device instead.

### Protocol

| Protocol       | Description                                                                                                                                                                                                                                                                                              |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DMX            | Compatible with Entec Pro, Lynx DMX, DIYC RPM, DMXking.com, and DIYblinky.com dongles. Universes are exactly 512 bytes, except for DIYblinky, where they can be up to 3036 bytes.                                                                                                                        |
| LOR            | LOR controllers attached to any LOR dongle. Max of 8 channels at 9600 baud. Max of 48 channels at 57600 baud. Max of 96 channels at 115200 baud.                                                                                                                                                         |
| LOR Optimised  | LOR controllers attached to any LOR dongle. LOR Optimised is designed to use some of the more advanced commands to reduce the amount of bytes sent out the LOR network. Setup all the controllers that are on this LOR network so that xLights will know which Unit ID's to utilize for each controller. |
| OpenDMX        | Compatible with Entec Open DMX, LOR dongle, D-Light dongle, and any other FTDI-based USB to RS-485 converter.                                                                                                                                                                                            |
| Pixelnet       | Pixelnet controllers attached to a USB Lynx Pixelnet dongle.                                                                                                                                                                                                                                                     |
| Pixelnet-Open  | Pixelnet controllers attached to a generic USB to RS485 dongle with FTDI chipset.                                                                                                                                                                                                                        |
| Renard         | Renard controllers connected to a serial port or a USB dongle. 2 stop bits are set automatically. Max of 42 channels at 9600 baud. Max of 260 channels at 57600 baud                                                                                                                                     |
| D-Light        | D-Light controllers attached to a D-Light dongle. Max of 8 channels at 9600 baud. Max of 48 channels at 57600 baud. Max of 96 channels at 115200 baud.                                                                                                                                                   |
| Generic Serial | Generic Serial type sends raw channel data to the serial port. This is intended for Arduino type controllers. Eight data bits, no parity bit, and one stop bit (8N1) is the only supported configuration.                                                                                                |

### Prefix and Postfix

**(Generic Serial)** Text that is sent before and after the channel data of each frame, if your device expects it.

### Serial Ports on an FPP

If the USB adapter is plugged into a Falcon Player instead of this computer, set both **Vendor** and **Model/Category** to **FPP**. The settings then are:

| Option | Description |
| --- | --- |
| **IP Address** | The address of the FPP. |
| **FPP Proxy IP/Hostname** | The proxy, if the FPP is behind another one. |
| **Protocol** | The protocol of the serial device. |
| **Port** | The port on the FPP: ttyS0 to ttyS5, ttyUSB0 to ttyUSB5, ttyACM0 to ttyACM5, ttyAMA0, i2c-1, spidev0.0 or spidev0.1. |
| **Speed** | 9600 to 921600. Only for the tty ports, and not shown for protocols with a fixed speed. |
| **I2C Device** | The address of the device (0x00 to 0x7F). Only for the i2c port. |
| **Speed (kHz)** | The speed of the SPI port. Only for the spidev ports. |

## LOR Optimised

LOR Optimised is much closer to true LOR protocol and utilizes some of the more advanced commands.

![The settings of a LOR Optimised controller with one AC Controller](<../../../.gitbook/assets/controllers-lor-optimised-settings.png>)

First, set an **Id** of the output, this is **not** the LOR unit ID of a controller box, it is a unique ID that xLights will use to direct the channel data to this output. The port is the serial port of the dongle in use, and **Speed** is adjustable. NOTE: Older black or white LOR dongles do not support speeds over 115200. Only the red LOR dongle will support higher speeds. **Description** is a user defined value to identify the controller. The **Devices** setting (1 to 100) sets the number of LOR controllers. Based on this number, the settings grid will add settings for each LOR controller.

{% hint style="info" %}
**iPad:** The settings of the LOR devices are not on the iPad. Set them on a computer.
{% endhint %}

![The settings of one LOR device](<../../../.gitbook/assets/image (669).png>)

The settings grid will list each LOR controller with these settings:

| Option | Description |
| --- | --- |
| **Delete this device** | Removes this LOR controller. |
| **Device Type** | **AC Controller**, **RGB Controller**, **CCR**, **CCB**, **Pixie2**, **Pixie4**, **Pixie8** or **Pixie16**. |
| **Channels** | The number of channels of this controller board. For a Pixie it is **Channels Per Port**. |
| **Unit ID** | The unit ID of the controller (1 to 255). |
| **Unit ID - Hex** | The same number the way LOR writes it. You can't change it here. |
| **Address Mode** | **Normal**, **Legacy** or **Split**. Pixie controllers do not have it. |
| **Description** | Your own description of the controller. |

The unit ID can be very confusing, as LOR uses a hexadecimal system for numbering their unit IDs. Units 1 to 16 are 0x01 to 0x10, and units 17 to 32 are 0x11 to 0x20. Make sure the number in **Unit ID - Hex** matches the LOR unit ID in their software.

Note: xLights cannot set the unit ID in the controller. This must be done via the LOR software or from the DIP switches on the controller board if applicable.
