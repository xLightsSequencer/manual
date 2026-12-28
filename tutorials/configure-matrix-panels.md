# Configure Matrix Panels

## **Configure P10 Matrix Panels**

In this example, the setup consists of 8 P10 panels (4 high x 2 wide) driven by a BeagleBone Black (BBB) with an Octoscroller, running the Falcon Player (FPP). We call this controller FPPBB. The process is the same for a Raspberry Pi running FPP with a panel hat or a ColorLight card.

You need a panel matrix on the FPP before xLights can upload to it. If the FPP is new, first do the steps in [BBB FPP definition](#bbb-fpp-definition), and then come back here.

{% hint style="info" %}
**iPad:** You can do all of this on the iPad too, because FPP is open source. The settings have the same names, but the screens look different. See [Set Up Controllers](../chapters/chapter-seven-ipad/controllers-and-playback.md#set-up-controllers) and [Add a Model](../chapters/chapter-seven-ipad/layout-editor.md#add-a-model).
{% endhint %}

### Add the Controller

On the **Layout** tab, click **Controllers** at the top of the left panel. Then click **Add** and choose **Add E1.31/ArtNET/DDP**. We recommend the **DDP** protocol for P10 and P5 panels on an FPP. E1.31 also works, but this guide uses DDP.

![The Controllers page of the Layout tab with the Add menu open and Add E1.31/ArtNET/DDP marked](<../.gitbook/assets/matrix-add-controller.png>)

{% hint style="success" %}
You can also click **Discover**. xLights then looks for FPP devices on your network, adds them and fills in most of the settings.

* On a Mac, allow **Local Network** when macOS asks. Without it, xLights cannot find or reach the controller.
* On Linux, finding devices needs the Avahi service (`avahi-daemon`).
{% endhint %}

Select the new controller to see its settings.

![The Name and Description rows of the controller settings, set to FPPBB and P10Matrix](<../.gitbook/assets/matrix-controller-name.png>)

| Setting | Value in this example | Notes |
| --- | --- | --- |
| **Name** | FPPBB | |
| **Description** | P10Matrix | |
| **Vendor** | FPP | |
| **Model/Category** | LED Panels | Choose **LED Panels** or **Octoscroller** for a controller that only runs panels. |
| **Id** | 1 | Each controller must have its own number. |
| **Auto Layout Models** | Off | On, xLights works out the channels of the models itself. We turn it off here to set the numbers by hand. |
| **IP Address** | 192.168.5.200 | Use the address of your own FPP. |
| **Protocol** | DDP | |
| **Keep Channel Numbers** | On | Leave it on for an FPP. |
| **Channels** | 12288 | See below. |

**Channels** is the total number of channels of the matrix. To calculate it, multiply the channels per LED (3 in most cases) by the number of LEDs per panel (512 for a P10 panel). Then multiply the result by the number of panels (8 in this example).

$$
Channels Per LED  * LEDs Per Panel * Number Of Panels  = Channel Count
$$

For this example, the total number of channels is 3 x 512 x 8 = 12288.

![The settings of the FPPBB controller with FPP, LED Panels, DDP and 12288 channels](<../.gitbook/assets/matrix-controller-settings.png>)

You can turn on **Auto Upload Configuration**. xLights then sends the configuration to the controller each time you turn on **Output to Lights**. This can cause a delay, so many people leave it off and upload by hand.

Click **Save** when complete. The button is red as long as there are changes that are not saved.

![The controller list with FPPBB and the red Save button](<../.gitbook/assets/matrix-controller-list.png>)

### Add the Matrix Model

Next, define a model for the panels. Stay on the **Layout** tab and click **Models** at the top of the left panel.

First select the Matrix button in the toolbar above the layout preview. Its tip is **Create new Matrix**.

![The Layout tab with the Matrix button marked in the model toolbar](<../.gitbook/assets/matrix-layout-toolbar.png>)

![The Matrix button, marked, between the Label button and the Poly Line button](<../.gitbook/assets/matrix-toolbar-button.png>)

Hold the left mouse button down in the layout preview, drag to the right, and release.

![The new matrix in the layout preview](<../.gitbook/assets/matrix-model-drawn.png>)

Next, set up the model. Set **Name** to P10Matrix (or any name you like) and **Direction** to **Horizontal**.

![The settings of the matrix model with 64 strings and 64 nodes per string](<../.gitbook/assets/matrix-model-settings.png>)

| Setting | Value in this example | Notes |
| --- | --- | --- |
| **# Strings** | 64 | The number of rows |
| **Nodes/String** | 64 | The number of columns |
| **Strands/String** | 1 | |
| **Starting Location** | Top Left | The same corner as in FPP |

{% hint style="info" %}
A single 32 x 16 P10 panel has 16 rows (height) and 32 columns (width). Four panels high is 4 x 16 = 64 rows. Two panels wide is 2 x 32 = 64 columns. Right-click the model in the layout preview and select **Node Layout** to see the order of the nodes.
{% endhint %}

All matrix settings are described in [Matrix Model](../chapters/chapter-four-tabs/models/matrix-model.md).

### Set the Start Channel

Set **Controller** in the model settings to **Use Start Channel**. Until you do, the start channel is gray and you cannot change it.

Then click **Start Channel** and the **...** button at the end of the row.

![The Start Channel row with the ... button marked](<../.gitbook/assets/matrix-start-channel-row.png>)

Set **Count from** to **The start of a controller**, and choose FPPBB as the **Controller**. Keep **Channel** at 1 and click **OK**.

![The Start Channel window with Count from and Controller marked, set to the start of the controller FPPBB](<../.gitbook/assets/matrix-start-channel-dialog.png>)

The start channel is now `!FPPBB:1`. xLights works out the end channel for you.

![The model in the list of models with its start and end channel](<../.gitbook/assets/matrix-model-list-row.png>)

{% hint style="success" %}
xLights can also do this for you. Set **Controller** in the model settings to FPPBB instead of setting a start channel. The controller must have **Auto Layout Models** on for that.
{% endhint %}

### Connect the Model to the Panel Matrix

Under **Controller Connection** in the model settings:

1. Set **Protocol** to the entry for LED panels: **LED Panel Matrix**, **LED Panel Matrix - Hat/Cap/Cape** or **LED Panel Matrix - ColorLight**. All three are in the list. Hat/Cap/Cape is for an Octoscroller or a panel hat. ColorLight is for a ColorLight card. The first one works with both.
2. Set **Port** to the number of the panel matrix on the FPP. Port 1 is **Panel Matrix 1**.

Click **Save** when done.

![The Models page with the P10Matrix model and the Save button marked](<../.gitbook/assets/matrix-models-save.png>)

### Upload Config to FPP

Click **Controllers** at the top of the left panel again. Select the FPPBB controller and click **Upload Output**. This sets the start channel of the panel matrix in FPP for you.

![The buttons below the controller list with Upload Output marked](<../.gitbook/assets/matrix-upload-output.png>)

If xLights tells you that the controller has no such panel matrix, add it on the FPP first. If it tells you that the matrix is of another type, choose the other **Protocol** for the model.

### **BBB FPP definition**

{% hint style="info" %}
The pictures in this part are from an older version of FPP. In yours, the pages can look different and some names can have changed.
{% endhint %}

Open the web page of the FPP. Enter its IP address in a web browser, or select the controller in xLights and click **Open** below the list.

![The home page of the Falcon Player web interface](<../.gitbook/assets/image (503).png>)

On older FPP versions, set the FPP to bridge mode for testing. When you run your show, you can use bridge mode or FPP remote mode. Both work with DDP. You do not have to set up channel inputs, because DDP handles that for you.

Open the **Input/Output Setup** menu and select **Channel Outputs**.

![The Input/Output Setup menu of FPP with Channel Outputs](<../.gitbook/assets/image (1189).png>)

On the LED Panels page, set these options:

| Option | Value |
| --- | --- |
| Enable LED Panel Output | On |
| Panel Layout | 2 x 4 in this example |
| Start Channel | **Upload Output** in xLights should have set this. Check that it matches the start channel of the model in xLights. |
| Single Panel Size | The panel size and the scan rate. For most indoor P10 panels this is 32x16 1/8 Scan. |
| Channel Count | FPP calculates this. It must match the model in xLights. |
| Model Start Corner | The same as **Starting Location** in xLights |
| Default Panel Color Order | What the maker of the panels recommends. Makers use different orders, so you may have to try them all to find the right one. |
| Brightness | The brightness of the panels. In this version, 10 is 100% and 1 is 10%. |

Keep the other options at their defaults.

![LED Panel Output Page](<../.gitbook/assets/image (274).png>)

The vertical arrows are the up and down arrows printed on the back of the panels. The panel layout is shown as if you look at the **front** of the panels. O-1, O-2, O-3 and so on are the output ports on the Octoscroller. P-1, P-2, P-3 and so on are the order of the panels on each output. The first panel connected to an output is P-1, the second panel is P-2 and so on.

![Octoscroller](<../.gitbook/assets/image (1015).png>)
