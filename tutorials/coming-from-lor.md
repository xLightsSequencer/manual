# Coming from LOR

## Running LOR Controller in DMX Mode

### LOR to DMX Channel conversion

The following table shows which DMX address a 16-channel LOR controller gets from its unit ID. For example, a controller with unit ID 03 uses DMX channels 33 to 48.

| LOR Unit ID | DMX Address | LOR Unit ID | DMX Address |
| ----------- | ----------- | ----------- | ----------- |
| 01          | 1           | 11          | 257         |
| 02          | 17          | 12          | 273         |
| 03          | 33          | 13          | 289         |
| 04          | 49          | 14          | 305         |
| 05          | 65          | 15          | 321         |
| 06          | 81          | 16          | 337         |
| 07          | 97          | 17          | 353         |
| 08          | 113         | 18          | 369         |
| 09          | 129         | 19          | 385         |
| 0A          | 145         | 1A          | 401         |
| 0B          | 161         | 1B          | 417         |
| 0C          | 177         | 1C          | 433         |
| 0D          | 193         | 1D          | 449         |
| 0E          | 209         | 1E          | 465         |
| 0F          | 225         | 1F          | 481         |
| 10          | 241         | 20          | 497         |

## Running LOR in DMX mode

You can run LOR controllers that support DMX together with your other DMX lights. xLights then sends DMX instead of the LOR protocol, either through a DMX dongle on your computer or through an E1.31 to DMX bridge on your network.

The following diagram shows an example of how LOR controllers can be connected in DMX mode. The table above shows which DMX address belongs to which unit ID.

![A computer, a DMX dongle, DMX devices and LOR controllers wired in one DMX line](<../.gitbook/assets/lor-dmx-topology.png>)

If the controller has no switches for its unit ID, use the LOR Hardware utility to set it. This is a Windows program from Light-O-Rama.

![The LOR Hardware utility](<../.gitbook/assets/lor-hardware-utility.png>)

The next diagram shows an example of the addresses of LOR controllers in a DMX universe. The controllers can be connected in any order. They do not have to follow the order of their start addresses.

![A DMX line with the start address and the last channel of each controller](<../.gitbook/assets/lor-dmx-channel-setup.png>)

## Converting a LOR sequence and importing into xLights

_This section is based on a video created by Clyde Lindsey._

First make sure that all channels of the controller are defined in LOR and are in sequence. In LOR, **Tools > Channel Configuration** shows a window similar to this one.

![The Channel Configuration window of LOR with the 16 channels of unit 03](<../.gitbook/assets/lor-channel-configuration.png>)

If channels are missing, use **Add Channels** to add the missing (unused) channels.

In the picture, the unit ID is 03 and the circuits run from 1 to 16. In the table above, unit ID 03 starts at channel 33. If you have no units 01 and 02 in LOR, add them, so that the channels before 33 exist too. Insert a device above unit 03, as a LOR 16 channel device with unit ID 01. Do the same for unit ID 02.

![The Add Device window of LOR, adding unit 02 as a 16 channel device](<../.gitbook/assets/lor-add-device.png>)

Channels 1 to 32 (units 01 and 02) are now defined, even if you do not use them in LOR. Channels 33 to 48 belong to unit 03 and are the ones we need.

![The LOR sequence with units 01 and 02 above unit 03, and the Channel Settings window](<../.gitbook/assets/lor-channel-settings.png>)

{% hint style="info" %}
The channel numbers must match if you use a data layer or **Tools > Convert**, or if xLights must control the LOR controllers directly. If you only use **Import Effects**, you match the channels by name and the numbers do not matter.
{% endhint %}

### Controller definition

Next, define the same channels in xLights. You do this on the **Controllers** page of the **Layout** tab.

{% hint style="info" %}
**iPad:** The iPad can import LOR sequences, but it cannot send to a LOR or DMX adapter. Use an E1.31 to DMX bridge on your network, or an FPP, or run the show from a computer.
{% endhint %}

#### With a USB adapter

1. Click **Add** and choose **Add DMX/LOR/DLight/Renard**.
2. Set **Protocol** to **LOR**.
3. Set **Port** to the port of your adapter.
4. Set **Speed** to the speed that your LOR network uses. If you do not know it, try the speeds one by one.
5. Set **Channels** to the number of channels, here 48 or more. The picture below still shows 512, the number that a new controller starts with.

{% tabs %}
{% tab title="Windows" %}

The ports are named COM1, COM2 and so on. Device Manager in Windows shows the number of your adapter under **Ports (COM & LPT)**.
{% endtab %}

{% tab title="Mac" %}

Plug in the adapter first. Its name starts with `/dev/cu.`.
{% endtab %}

{% tab title="Linux" %}

Plug in the adapter first. The names of USB adapters usually start with `/dev/ttyUSB` or `/dev/ttyACM`.
{% endtab %}
{% endtabs %}

![A LOR controller on COM3 in the list of controllers, with its settings](<../.gitbook/assets/lor-serial-controller.png>)

Some LOR setups lag behind the music this way, because the line is too slow for all the channels. You can then:

* Set **Protocol** to **LOR Optimised**. It sends less data. Set **Devices** to the number of LOR controllers you have. Then set the **Device Type**, the number of channels and the **Unit ID** of each one, as they are on the real controllers.
* Use an E1.31 to DMX bridge, as described next, and run the LOR controllers in DMX mode.

See [USB Controller](../chapters/chapter-four-set-up/lighting-networks/usb-controller.md) for all the settings, also those of [LOR Optimised](../chapters/chapter-four-set-up/lighting-networks/usb-controller.md#lor-optimised).

#### With an E1.31 to DMX bridge

This is the better choice if you can use it.

1. Click **Add** and choose **Add E1.31/ArtNET/DDP**.
2. Set **IP Address** to the address of the bridge, and **Protocol** to **E131**.
3. Set the universe and the number of channels.

![An E1.31 controller in the list of controllers, with its settings](<../.gitbook/assets/lor-e131-controller.png>)

The three devices in this example need 48 channels. We use 64 channels in universe 1, so that there is room for one more LOR controller later.

### Model definition

Next, create models that match the LOR channels of unit 03.

![The settings of the model Small Tree 1 in xLights, with one string, one light and start channel 33](<../.gitbook/assets/lor-model-small-tree.png>)

Let's say that these are 16 small trees with one channel each. On the **Layout** tab, add a tree and set it up like this:

| Setting | Value |
| --- | --- |
| **Name** | Small Tree 1 |
| **String Type** | **Single Color** |
| **# Strings** | 1 |
| **Lights/String** | 1 |
| **Strands/String** | 1 |
| **Controller** | **Use Start Channel** |
| **Start Channel** | 33 |

Set **String Type** first. Until you do, **Lights/String** is called **Nodes/String**. You can only change **Start Channel** when **Controller** is set to **Use Start Channel**.

The start channel is 33 and not 1, because 33 is the first channel of unit 03.

Then copy the model, change the name to Small Tree 2 and set its start channel to 34. Repeat this for all 16 channels. The last one has start channel 48.

{% hint style="success" %}
If unit 03 has channels that you do not use, you do not need a model for them. For example, if channels 10 to 14 of unit 03 are not used, create 9 trees for channels 1 to 9 and 2 trees for channels 15 and 16. The last two have start channels 47 and 48. This is different for the controller. There you must cover the whole range of channels from 1 onwards.
{% endhint %}

Move the trees to the right places in the layout preview, and click **Save**.

### Import sequence data

Create a new musical sequence, add timing tracks if you want them, and add the models to it. See [New Sequence](../chapters/chapter-five-menus/file/new-sequence.md).

Choose **Import > Import Effects**. Go to the folder with your LOR sequence. In the list of file types, choose **LOR Music Sequences (\*.lms)**, select the file and open it.

![The window to choose a file to import, with the file type LOR Music Sequences marked](<../.gitbook/assets/image (628).png>)

xLights can import these LOR files:

| File | Made by |
| --- | --- |
| .lms | LOR music sequences |
| .las | LOR animation sequences |
| .lpe | LOR Pixel Editor |
| .loredit | LOR S5. Faces in the sequence also become timing tracks for lip sync. |
| .sup | SuperStar |

The **Import Effects** window opens. Your xLights models are on the left. The LOR channels are on the right.

![The Import Effects window with xLights models on the left and LOR channels on the right, nothing mapped yet](<../.gitbook/assets/lor-import-unmapped.png>)

Leave **Map strands and CCR ribbons** off for this example.

1. Click the row of a model.
2. Double-click the LOR channel for it in the list on the right. You can also drag the channel to the row.
3. Repeat this for all the models.

The pictures are from a show with pixel arches. There, each LOR channel goes to one node of an arch instead of to a whole model.

**Auto Map** fills in everything that has the same name in both. If your xLights models have the names of your LOR channels, this saves a lot of work. The other options are described in [Import](../chapters/chapter-five-menus/import.md).

When you are done, click **Save Map...** first, so that you can use the mapping again for your other sequences. Use **Load Map...** to open it. The file type can stay on **Text Mapping (\*.xmap)**.

Click **Import** to start.

![The Import Effects window with the nodes of an arch mapped to LOR channels and the Import button marked](<../.gitbook/assets/lor-import-mapped.png>)

Hold **Shift** and double-click the name of a model in the sequencer to see its strands. Double-click a strand to see the effects on its nodes.

![The nodes of the model Arch1 in the sequencer with the imported effects](<../.gitbook/assets/lor-imported-node-effects.png>)

Click **Render All** in the toolbar and play the sequence.

![The Render All button, marked, to the right of the save buttons](<../.gitbook/assets/lor-render-all.png>)

{% hint style="info" %}
**iPad:** Choose **Tools > Import Effects...** in an open sequence. See [Import Effects](../chapters/chapter-seven-ipad/sequencing.md#import-effects). The iPad cannot read .xmap files from a computer. It uses its own mapping files.
{% endhint %}

{% hint style="success" %}
**If you import a singing face and your model has several channels, map the channels to the rows of the nodes, not to the row of the model.** Click the arrow in front of the model, and then the one in front of the strand, to see the nodes.
{% endhint %}

{% hint style="success" %}
**Tools > Convert** can show you which xLights channel each LOR channel becomes. Turn on **List every channel in the messages (LOR and HLS files)** and convert the file once. See [Convert](../chapters/chapter-five-menus/tools/convert.md).
{% endhint %}

### Use a data layer instead

You can also bring in the LOR data as a data layer. This is quicker, because you do not map anything. But you cannot edit the data afterwards, and the channel numbers in LOR and xLights must match.

Open **File > Sequence Settings**, go to **Data Layers** and click **Import**. See [Sequence Settings](../chapters/chapter-five-menus/file/sequence-settings.md).

## Common Scenarios

### Scenario 1

**A user still has 8 LOR controllers this year. How should they be set up? Should they run in DMX mode if they support it?**

If the controllers support DMX, that is the simplest choice. Put them in DMX mode, and xLights can run everything. You can import your LOR sequences, edit them and play them.

You can also leave them in LOR mode. The number of channels is then limited by the speed of the LOR line. With the **LOR** protocol, 48 channels at 57600 or 96 channels at 115200 is a safe number. 8 controllers of 16 channels have 128 channels, so use **LOR Optimised** in that case.

### Scenario 2

**A user has an E682 and an E6804 that run pixels, and 2 CMB16 and 1 CMB24 controllers. How should they be set up and connected? Is a crossover cable needed?**

Plug in the USB adapter. Use the same port that LOR uses. You do not need a crossover cable on a LOR network.

Add a controller with **Add DMX/LOR/DLight/Renard** and set **Protocol** to **LOR**. Set **Channels** to at least 56, which is 16 + 16 + 24. Set the **Port**. Below it, add the E68x controllers with **Add E1.31/ArtNET/DDP**, with universes of 510 channels.

### Scenario 3

**A user has the LOR USB adapter on COM4. How should it be set up?**

| Setting | Value |
| --- | --- |
| **Protocol** | LOR |
| **Port** | COM4 |
| **Speed** | 57600 |
| **Channels** | 48, for example, which is 3 controllers of 16 channels |

A speed of 250000 is for DMX. For DMX, xLights sets the speed for you.

On a Mac or on Linux, the port has another name. See [With a USB adapter](#with-a-usb-adapter).

### Scenario 4

**A user has LOR and DMX channels mixed: LOR controllers 1, 2 and 3, then DMX universe 1 channels 1 to 126, then LOR controllers 4 and 5, then DMX universe 1 channels 127 to 183. How should this be set up?**

#### Option 1

Run the LOR controllers in DMX mode and use universe 1 for everything.

The DMX channels are 1 to 183. Put the LOR controllers after them. In the table at the top of this page, the first free address after 183 is 193, which is unit ID 0D. The five controllers have 5 x 16 = 80 channels. With unit IDs 0D, 0E, 0F, 10 and 11 they use channels 193 to 272, so the universe needs 272 channels. You can reserve more channels for later, up to 510 or 512.

#### Option 2

Keep them apart: DMX in universe 1, LOR in universe 2, and the RGB controllers from universe 3 onwards.

{% hint style="success" %}
**Tools > Convert** needs every LOR channel in xLights, including the empty ones in between. Put your LOR controllers first in the list of controllers, and then your other controllers in the same order as in your LOR sequences. Otherwise the messages say that channels are not mapped.
{% endhint %}

{% hint style="success" %}
**Import > Import Effects** maps by model, so the channel numbers do not matter. A data layer uses the channel numbers, so they must be the same in LOR and in xLights.
{% endhint %}

{% hint style="success" %}
When importing timing grids, xLights searches the LMS file for a section called \<timingGrids> with a subsection called \<timingGrid> that has the attribute type="freeform". If you can't import a LOR timing grid, open the LMS file in an editor that shows XML, such as Notepad++ on Windows, and search for these terms.
{% endhint %}
