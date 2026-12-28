# Controllers Settings

{% hint style="info" %}
As described under [Quick Start Guide](../../chapter-two-quick-start-guide/), you can start with a default set of configuration values and then come back to change or update the details before testing your lights physical output. Or you can choose not to define any controllers at the beginning, until you wish to test from within xLights.
{% endhint %}

## Controllers List

![The Controllers page, with the controller list at the top and the settings of the selected controller below it](<../../../.gitbook/assets/controllers-list-and-settings.png>)

The controllers are on the **Controllers** page of the **Layout** tab. The page is divided into two parts. The list at the top displays all the controllers defined by the user. The grid below it displays the settings for the currently selected controller.

{% hint style="info" %}
**iPad:** Choose **Tools > Edit Layout…** and tap **Controllers**. The settings are the same, in groups such as **Hardware**, **Network** and **Output**. Touch and hold a controller for its menu.
{% endhint %}

Each controller should be defined as a single line in the controller list. These controllers are then used to determine the start channels for the models. The start channels can be automatically set by xLights or manually set up by the user.

![One controller in the list, with its protocol, address, universes, channels and description](<../../../.gitbook/assets/controllers-list-row.png>)

Click the arrow in front of a controller to see the ports that have models on them, and the models on each port with their channels.

**Show All Info** shows the list in a larger window with every column. A few columns, such as **Port Brightness** and **Proxy**, are hidden in the normal list.

### Working in the List

| To | Do this |
| --- | --- |
| Change the order | Drag a controller up or down. The order decides which channels each controller gets. |
| Find a controller | Type part of its name in **Filter controllers...**. |
| Open the Visualiser | Double-click the controller. |
| Open its web page | **Ctrl** or **Shift**+double-click the controller (**Cmd** or **Shift** on a Mac). |
| Select all controllers | **Ctrl+A** (**Cmd+A** on a Mac) |
| Delete the selected controllers | **Delete** or **Backspace** |

Right-click a controller for this menu:

| Menu item | Description |
| --- | --- |
| **Insert E1.31/ArtNET/DDP**, **Insert NULL**, **Insert DMX/LOR/DLight/Renard** | Adds a controller at this place in the list. |
| **Activate**, **Activate in xLights Only**, **Deactivate** | Sets [Active](#active) for the selected controllers. |
| **Delete** | Deletes the selected controllers. |
| **Unlink from Base Show Folder**, **Promote to Base Show Folder** | See [Base Show Folder](../directories.md#base-show-folder). |
| **Show on Layout** | See [Show on Layout](#show-on-layout). |
| **Upload Output** | See [Upload Output](#upload-output). |
| **FPP Connect** | Opens [FPP Connect](../../chapter-five-menus/tools/fpp-connect.md) for this controller only. |
| **Sort** | Sorts the list by name, ID, IP, FPP proxy, controller model or controller protocol. |
| **Expand All Controllers**, **Collapse All** | Opens or closes all controllers in the list. |

While the **Controllers** page is open, you can also right-click the layout preview and choose **Show Models Not On Controller**. It marks the models that you have not put on a controller yet.

{% hint style="info" %}
**iPad:** Drag to change the order, double-tap to open the web page, and swipe a controller to delete it. **Sort** is in the **+** menu.
{% endhint %}

### Controller Types

| Type | In the Add menu | Description |
| --- | --- | --- |
| USB | **Add DMX/LOR/DLight/Renard** | DMX, Pixelnet, LOR dongle, LOR Optimised, D-Light, Renard, OpenDMX or Generic Serial controllers |
| Ethernet | **Add E1.31/ArtNET/DDP** | E1.31, ArtNet, DDP, OPC, KINET or Twinkly controllers |
| Null | **Add NULL** | "Empty" controllers |

### Save

Click **Save** in the bar below the layout preview. It saves the controllers to the "xlights\_networks.xml" file in the current show directory, together with your layout. The **Save** button turns red while there are unsaved changes.

{% hint style="info" %}
**iPad:** Tap the save button at the top of the layout editor. It has an orange dot while there are unsaved changes.
{% endhint %}

### Adding Controller

To add a controller, click **Add** and choose the controller type.

![The Add button with its menu open](<../../../.gitbook/assets/controllers-add-button.png>)

{% hint style="info" %}
**iPad:** Tap **+** and choose **Ethernet**, **Serial** or **Null**.
{% endhint %}

### Discovery

**Discover** automatically finds controllers that are switched on and attached to the local network. It looks for FPP, WLED, Pixlite (Advatek), Twinkly, ArtNet and DDP controllers.

* WLED controllers that announce themselves on the network are added as DDP controllers with **Auto Size**, **Auto Layout Models** and **Full xLights Control** ticked, so you can put models on their ports right away.
* A new FPP is set to **xLights Only**, see [Active](#active).

xLights asks before it adds new controllers. It also asks what to do if something does not match a controller you already have:

| Question | When | Choices |
| --- | --- | --- |
| **Mismatch IP** | A controller has the same name and protocol, but another IP address. | **Yes** changes the IP address, **Add New** adds a second controller, **Skip** does nothing. |
| **Mismatch controller name** | A controller has the same IP address, but another name. | You can take over the new name. |
| **Multiple Hostnames** | Several devices on your network have the same name. | A warning. Give each device its own name. |

{% hint style="info" %}
**iPad:** Tap **+** and then **Discover…**. The iPad must be on the same Wi-Fi network as the controllers. All questions are together on one page.
{% endhint %}

## Controller Settings Grid

![The first rows of the settings of a Falcon F16V3 controller](<../../../.gitbook/assets/controllers-settings-grid.png>)

The controller setting grid displays the settings for the currently selected controller. If no controller is selected, the grid displays [the settings that apply to all controllers](../set-up.md#settings-for-all-controllers). The controller settings vary based on the controller type and the settings selection.

{% hint style="info" %}
You can't change the settings while **Output to Lights** is on or while the layout is locked. A controller that comes from the base show folder must be unlinked first.
{% endhint %}

### Name

The controller name needs to be unique for each controller. This name is used by xLights to map the models to the controllers.

![The rows Name and Description](<../../../.gitbook/assets/controllers-name-description.png>)

### Description

The description field can be added by the user to add more details about the controller.

### Id

![The row Id with the value 64005](<../../../.gitbook/assets/controllers-id.png>)

A unique number for the controller (1 to 65335), for use with start channel addressing. E1.31, ArtNet, OPC and KINET controllers do not have this row. E1.31 and ArtNet controllers use **Start Universe** instead.

### Active

![The row Active with its list open: Active, Inactive and xLights Only](<../../../.gitbook/assets/controllers-active.png>)

The **Active** drop-down determines if a controller is used when **Output to Lights** is turned on.

| Choice | Description |
| --- | --- |
| **Active** | xLights, xSchedule and FPP all send data to the controller. |
| **Inactive** | No data is sent. |
| **xLights Only** | Data is only sent from xLights. In xSchedule and on an FPP, the controller is inactive. |

**xLights Only** is intended for FPP type controllers being used in Master/Slave mode, where each FPP already has its own copy of the sequence.

Set a controller to **Inactive** when it is not plugged in, for example because you are testing a different controller. Trying to send data to a controller that is not connected can in some cases cause delays and lags on the output. A controller that is not active is "grayed out" in the list.

### Vendor, Controller, & Variant

![The rows Vendor, Model/Category and Variant set to a Falcon F16V3](<../../../.gitbook/assets/controllers-vendor-model-variant.png>)

The **Vendor**, **Model/Category** and **Variant** fields are used to set which hardware controller will be used. xLights will use this information to determine what protocols are supported and the maximum number of universes and channels allowed. Not all controller types require the variant field to be populated. If the controller being used is not listed, leave the fields blank.

{% hint style="info" %}
**iPad:** The second field is called **Model**.
{% endhint %}

### Auto Size

![The row Auto Size, ticked](<../../../.gitbook/assets/controllers-auto-size.png>)

When **Auto Size** is enabled, xLights will automatically adjust the controller's channel size based on the controller connections. This option only works when **Auto Layout Models** is enabled. It will **not** work with absolute or universe addressing.

### Auto Layout Models

![The row Auto Layout Models, ticked](<../../../.gitbook/assets/controllers-auto-layout-models.png>)

When **Auto Layout Models** is enabled, xLights will automatically change the models start channels based on the controller connections. It is on for new controllers.

### Auto Upload Configuration

![The row Auto Upload Configuration, not ticked](<../../../.gitbook/assets/controllers-auto-upload.png>)

When enabled, xLights will automatically upload the controller configuration when **Output to Lights** is turned on. You only see it for controllers that support it: FPP based controllers, ESPixelStick V4 and PowerDMX.

{% hint style="warning" %}
If a controller with this option can't be reached, it takes longer before **Output to Lights** starts.
{% endhint %}

### Full xLights Control

![The row Full xLights Control, ticked, with Default Port Brightness and Default Port Gamma below it](<../../../.gitbook/assets/controllers-full-xlights-control.png>)

When **Full xLights Control** is enabled, an upload also erases the configuration of all ports that xLights does not use. Without it, those ports keep the settings they have on the controller. You only see it for controllers that support it.

Two more settings appear when it is ticked. They are used for ports where the model does not set its own value:

* **Default Port Brightness** (5 to 100, default 100)
* **Default Port Gamma** (0.1 to 5.0, default 1.0)

Not every controller has both.

### Monitor

When enabled, the show player checks if the controller can be reached, with a ping or with other network traffic. It is on by default. xLights turns it off when you choose a HinksPix, AlphaPix, Genius, Dragon 8 or VIVID 8 controller.

### Suppress Duplicate Frames

![The row Suppress Duplicate Frames, not ticked](<../../../.gitbook/assets/controllers-suppress-duplicate-frames.png>)

By default, data will be sent every output frame. If this option is enabled, xLights will only output data if the data is different from the previous frame. This is useful for slow controllers to prevent lag. Most E1.31 and DDP controllers should not enable this option.

### FPP Proxy IP/Hostname

![The row FPP Proxy IP/Hostname with the address 192.168.1.2](<../../../.gitbook/assets/controllers-fpp-proxy.png>)

This is needed when an FPP device is being used as proxy or bridge between your home network and show network, where the controllers are attached. This is typically the Wi-Fi IP of an FPP that bridges the Wi-Fi and Ethernet networks. The FPP Proxy IP/Hostname option is used in conjunction with FPP 2.8+ Controller Proxy.

If all your controllers are behind the same FPP, use **Global FPP Proxy** instead, see [Settings for All Controllers](../set-up.md#settings-for-all-controllers).

### Last Input / Output Dates

![The rows Last Input Upload and Last Output Upload](<../../../.gitbook/assets/controllers-last-upload.png>)

**Last Input Upload** and **Last Output Upload** show when xLights last sent the input settings and the port settings to the controller. They say **Never** until the first upload. These dates help you to see whether you have uploaded since your last change.

{% hint style="info" %}
**iPad:** These two rows are not on the iPad.
{% endhint %}

### Show on Layout

This draws the controller as a box in the layout preview. Move it to where the controller hangs in your yard, to help you plan your wiring.

| Choice | Description |
| --- | --- |
| **Off** | The controller is not drawn. This is the default. |
| **Controller Tab Only** | Drawn while the **Controllers** page is selected. |
| **Layout Panel** | Drawn anywhere in the layout editor, but not during playback. |
| **Always** | Drawn everywhere. |

When it is on, you can also set **Show Label**, to draw the name of the controller, **Label Size (%)** (25 to 400), and the position, scale and rotation of the box. **Locked** stops you from moving the box by accident.

## USB Controller

USB Controller type is used to define a DMX, Pixelnet-Open, LOR dongle, LOR Optimised, D-Light, Renard, or OpenDMX controller. The USB type can be used for physical serial ports on the computer or "virtual" serial ports using a USB FTDI adapter.

![The Add menu with Add DMX/LOR/DLight/Renard highlighted](<../../../.gitbook/assets/controllers-add-menu-serial.png>)

{% content-ref url="usb-controller.md" %}
[usb-controller.md](usb-controller.md)
{% endcontent-ref %}

## Ethernet Controller

Ethernet Controller type is used to define an E1.31, ArtNet or DDP controller, and a few others. The controller will be attached to the computer through the Ethernet or Wi-Fi interface.

![The Controllers page with the Add menu open and Add E1.31/ArtNET/DDP highlighted](<../../../.gitbook/assets/controllers-add-menu.png>)

{% content-ref url="ethernet-controller.md" %}
[ethernet-controller.md](ethernet-controller.md)
{% endcontent-ref %}

## NULL Controller

NULL controller type is used to generate channel blocks with no physical hardware or controller. This type of controller is used in setups, where the sequence output will not be used by xLights as a show player, but output data to be used for playback on a standalone controller.

![The Add menu with Add NULL highlighted](<../../../.gitbook/assets/controllers-add-menu-null.png>)

{% content-ref url="null-controller.md" %}
[null-controller.md](null-controller.md)
{% endcontent-ref %}

## Controller Buttons

![The status light and the buttons Visualise, Upload Input, Upload Output and Open](<../../../.gitbook/assets/controllers-buttons.png>)

The buttons are above the settings and work on the selected controller.

{% hint style="info" %}
**iPad:** The buttons are **Open**, **Open Proxy**, **Upload** and **Visualize**. **Upload** and **Visualize** are only there for controllers with open-source firmware, which have a green shield in the list. **Upload All…** in the **+** menu uploads to all of these controllers. Use the desktop version for other brands.
{% endhint %}

### Visualise

The **Visualise** button allows the user to visually arrange which models are connected to each controller. The controller needs a **Vendor** and **Model/Category** first.

{% content-ref url="controller-visualizer.md" %}
[controller-visualizer.md](controller-visualizer.md)
{% endcontent-ref %}

### Upload Input

**Upload Input** copies the universe inputs of the selected controller from xLights to the controller. If the controller has no IP address or uses multicast, xLights asks for the address.

{% hint style="info" %}
Input upload is for FPP, Falcon, SanDevices and ESPixelStick V4 controllers that use E1.31 or ArtNet. With DDP, only Falcon V3 and ESPixelStick V4 controllers need it. For other controllers the button is gray. Output upload is needed for all supported controller types.
{% endhint %}

This button is hidden if **Link Controller Upload** in the [Other preferences](../../chapter-five-menus/file/settings/other.md) is set to **Inputs and Outputs**. **Upload Output** then uploads both.

### Upload Output

**Upload Output** uses the controller connections of the models, set on the **Models** page or in the Visualiser, and uploads these settings to the controller. This feature is compatible with both universe/channel addressing and absolute addressing. It is available for these controllers:

| Vendor | Controllers | Upload on the iPad |
| --- | --- | --- |
| Advatek | All PixLite controllers | No |
| Experience Lights | Genius | No |
| Falcon | All except F-Prop | Only PiCap V2 |
| ForkInEye | ESPixelStick V3 and V4 | No |
| FPP | All capes and panels, not **Player Only** | Yes |
| Hanson Electronics | The boards that run FPP (rPi, HE123, Octoscrolla and oPi8) | Yes |
| HinksPix | All | No |
| HolidayCoro | AlphaPix | No |
| ILightThat | Baldrick | No |
| J1Sys | All | No |
| KulpLights | All | Yes |
| LOR | PixCon 16 | No |
| Mattos Designs | Dragon 8 | No |
| MICROCYB | All | Yes |
| Minleon | All | No |
| PowerDMX | All | No |
| RGB2Go | All | Yes |
| SanDevices | All | No |
| ScottNation | All | Yes |
| Wallys Lights | All | Yes |
| Wasatch Pixels | All | Yes |
| WLED | All except **2D Virtual Matrix (DDP)** | Yes |
| Your Pixel Store | VIVID 8 | No |

{% hint style="info" %}
The Visualise, Upload Input and Upload Output functions will not work if the controller is unmanaged. The **Managed** row in the settings is then not ticked. xLights sets this by itself when two controllers have the same IP address. While valid, this is highly **not** recommended and will disable these xLights functions.
{% endhint %}

### Open Controller

**Open** opens the web page of the currently selected controller in the default web browser. **Open Proxy** opens the web page of the FPP proxy. You only see it if a proxy is set for this controller or for all controllers.

### Delete

To delete a controller, select it in the list and press **Delete** or **Backspace**, or right-click it and choose **Delete**.

### Controller Status Indicator

![The green status light next to the buttons](<../../../.gitbook/assets/controllers-status-light.png>)

The light shows if the controller answers:

| Color | Meaning |
| --- | --- |
| Green | The controller answered. For serial ports, the port can be opened. |
| Red | The controller is not responding. |
| Gray | Not checked yet, or not known. |

Click the light to check the controller now. To see lights for all controllers in the list, set **Controller Ping Interval (seconds, 0 = off)** in the [Other preferences](../../chapter-five-menus/file/settings/other.md) to more than 0.

{% tabs %}
{% tab title="Windows" %}

xLights sends a ping to the controller. If the controller is behind an FPP proxy, xLights asks for its web page through the proxy.
{% endtab %}

{% tab title="Mac" %}

xLights asks for the web page of the controller. A controller without a web page shows red, although it may work.
{% endtab %}

{% tab title="iPad" %}

Tap the dot on the right side of a controller in the list to check it. Green is online, red is offline, gray is not checked yet, and orange means that the controller can't be checked.
{% endtab %}

{% tab title="Linux" %}

xLights asks for the web page of the controller. A controller without a web page shows red, although it may work.
{% endtab %}
{% endtabs %}
