# Model Settings

## **Model Settings**

The model settings determine the physical properties of the model or prop. These settings are critical for how xLights determines the render sequence data, start channels, and controller connections.

The settings are below the list on the **Models** page of the Layout tab. Select a model to see them. The first rows depend on the type of model and are described on the page of that model. The other rows are the same for all models.

{% hint style="info" %}
**iPad:** Open **Tools > Edit Layout…** and tap a model. Its settings are in sections with the same names. Preview, controller and start channel are under **Model**, and submodels, faces, states, aliases, names, node layout, wiring and dimming curve are under **Model Data**.
{% endhint %}

![Settings of a Single Line model](<../../../../.gitbook/assets/layout-model-settings-single-line.png>)

### **Name**

The name of the model. The Model name can be changed by clicking on the existing name and changing to a new value. Model groups and the open sequence take over the new name.

### # Strings

The # of Strings corresponds to the physical number of strings for that model and is generally 1.

### **Nodes/String**

Nodes per String denotes the number of nodes/pixels per string. If your model has 2 strings and 50 nodes per string, the total number of nodes is 100.

### **Lights/Node**

Lights per Node denotes the number of physical lights per node. (i.e. for pixel strips with 3 LEDs per controller chip, this would be 3).

### **Lights/String**

{% hint style="info" %}
Only available when a string type without separate nodes is selected, such as **3 Channel RGB**, **4 Channel RGBW** or **Single Color**.
{% endhint %}

Lights per String denotes the number of lights per string. This will be used instead of the Nodes/String and Lights/Node settings.

### Low Definition Factor

Only for a matrix or a sphere. It sets how much detail is rendered while **Low Definition Render** is ticked in the preferences, in percent (1 to 100). At 100 the model is always rendered at full detail. On the iPad it is **Low Def Factor** under **Model**.

<a id="start-location"></a>

### Starting Location

Location of the first pixel or first channel location. "Green Square" means the starting location is the green square on the layout and "Blue Square" means the starting location is the blue square.

![Single Line with a green square at the start and a blue square at the end](<../../../../.gitbook/assets/image (1145).png>)

## Controller

xLights has two systems to define model start channel locations. If the **Controller** dropdown is set to the name of a controller from the **Controllers** page of the Layout tab, the start channel will be auto generated based on the **Port** and **Model Chain** settings. **This is the preferred method of configuring start channels.**

![Controller, Start Channel and Model Chain rows with a controller selected](<../../../../.gitbook/assets/layout-model-controller-row.png>)

{% hint style="info" %}
If a controller does not appear in the dropdown, check that **Auto Layout Models** is ticked for it on the **Controllers** page of the Layout tab.
{% endhint %}

The dropdown also has **Use Start Channel**, to set the channels yourself, and **No Controller**, for a model that is not connected yet.

### Model Chain

When several models are connected one after another on the same port, **Model Chain** sets their order. **Beginning** means that the model is the first on the port. Otherwise it shows the model it comes after, such as `>Candy Canes-2`. Click the **...** button to choose. The row appears when the controller, the protocol and the port are set.

## Start Channel

![Controller set to Use Start Channel, with the start channel below](<../../../../.gitbook/assets/layout-model-use-start-channel.png>)

The Start Channel corresponds to the starting channel of the first node for the model. xLights will automatically calculate the end channel based on the model settings.

If the controller dropdown is set to "Use Start Channel", you set the **Start Channel** yourself. It can be a channel number, or it can follow another model.

In this example, the Start Channel has been set to start immediately after the ‘Candy Canes-2’ model.

![Start Channel of a model that starts after Candy Canes-2](<../../../../.gitbook/assets/layout-start-channel-end-of-model.png>)

xLights will automatically calculate the start channel and end channels, and if the ‘Candy Canes-2’ model’s channels change, then the start and end channels for this model will automatically be recalculated.

Click the **...** button to edit the start channel.

![Start Channel row with its ... button](<../../../../.gitbook/assets/layout-start-channel-edit-button.png>)

The start channel can be counted from the first channel of the show, a controller, a universe, or the start or end of another model. See [Setting Start Channels](changing-start-chanel.md).

![Start Channel window counting from a universe](<../../../../.gitbook/assets/layout-start-channel-dialog-universe.png>)

### Individual Start Channels

For models with multiple strands or elements, you can specify the start channel for each strand individually if required. This is useful where the channel numbering is not contiguous. Tick **Indiv Start Chans** to show a row for each string. It is available for models with more than one string that use **Use Start Channel**.

![Indiv Start Chans ticked, with a start channel for each string](<../../../../.gitbook/assets/layout-indiv-start-chans.png>)

## Shadow Model For

A shadow model uses the same lights as another model, but is defined in another way, for a unique render style or controller configuration. Choose the model it stands in for. This will disable the channel overlap warnings between the two, as the overlap is intentional.

## Motion Parent

Makes the model follow a moving part of a servo, skull or tilting light bar in the preview, for example a light on a moving arm. Choose that model in **Motion Parent** and the part in **Motion Part**. Lay this model out over the part at its rest position. See [Motion Parent and Motion Part](../dmx-model/dmx-servo-and-skull-models.md#motion-parent-and-motion-part).

## Description

A note for yourself about the model.

## Preview Display

The **Preview** setting controls whether the model is to appear in the House Preview screen and also which Preview layout screen. Click within the setting to open a list of all the available Previews. If you have created additional Preview layouts, they will be in the list.

The ‘Default’ value represents the default preview window.

![Preview list of a model, with Default, All Previews, Unassigned and 2nd Preview](<../../../../.gitbook/assets/layout-model-preview-list.png>)

‘All Previews’ indicates that the Model is to be displayed in all Preview Windows.

‘Unassigned’ indicates that the model will not be displayed as it is not assigned to a Preview window

‘Unassigned’ is sometimes useful where the same physical item has been re-defined using more than one model definition for ease of programming the effects. One of them should have the Preview set to ‘Unassigned’ and the other should not.

The ‘2nd Preview’ is one that has been user created.

{% hint style="info" %}
There are 4 rules to determine if a model shows up on a Preview. One of them is enough.

1. The model is assigned to the Preview.
2. The model is assigned to All Previews.
3. The model is a member of a model group that is assigned to the Preview.
4. The model is a member of a model group that is assigned to All Previews.
{% endhint %}

## **Strand / Node Names**

![Strand/Node Names row with its ... button](<../../../../.gitbook/assets/layout-strand-node-names-row.png>)

Click the **...** button to edit the strand and node names.

![Strand and node names of a singing face](<../../../../.gitbook/assets/layout-strand-node-names-dialog.png>)

Each strand and node can have a name assigned to it. This is useful where for example you have single channel models that are grouped together (singing faces, tombstones or DMX props etc). On the sequencer, double clicking on the strand reveals the nodes with meaningful names against them. Names are optional: a row that you leave empty uses its number. For DMX models, **Generate Node Names** fills in the names of the channels.

## Faces

This setting is used to specify the Faces definition for custom models that support Singing faces.

![Faces row with its ... button](<../../../../.gitbook/assets/layout-faces-row.png>)

Click the **...** button to edit the faces. The **Model Definitions** window opens, with a tab each for faces, states and submodels.

Functionality has been covered in the Singing Faces section.

{% content-ref url="../../../chapter-four-sequencer/singing-faces/" %}
[singing-faces](../../../chapter-four-sequencer/singing-faces/)
{% endcontent-ref %}

## Dimming Curves

![Dimming Curves row with its ... button](<../../../../.gitbook/assets/layout-dimming-curves-row.png>)

The Dimming Curves setting can be used to change or reduce the brightness of the lights of a specific model. It changes the data that is written to the FSEQ file and sent to the lights. Click the **...** button and choose the kind of curve:

| Option                                 | Description                                                                                             |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Brightness and gamma**               | One setting for all colors.                                                                             |
| **Curve from a file**                  | One curve for all colors, read from a text file with 256 numbers from 0 to 255, one on each line.       |
| **Brightness and gamma for each color**| Separate settings for red, green and blue. Use this to match the color of different kinds of lights.    |
| **Curve from a file for each color**   | A separate file for each color.                                                                         |

* **Brightness** (-100 to 100, default 0): 0 leaves the brightness unchanged and -100 turns the lights off. 99% of the time you reduce it, for example to -30.
* **Gamma** (0 to 50, default 1): 1 leaves the colors unchanged. A higher value makes the low levels darker.

![Dimming Curve window with the list of curve kinds open](<../../../../.gitbook/assets/layout-dimming-curve-dialog.png>)

These color values are a starting point if you want to match the colors of common lights:

| **Color**       | RGB Values        |
| --------------- | ----------------- |
| Orange          | R:255 G:37 B:0    |
| Orange          | R:255 G:48 B:0    |
| Darker Orange   | R:255 G:29 B:0    |
| Hot Pink        | R:255 G:0 B:93    |
| Turquoise       | R:8 G:255 B:143   |
| Congo Blue      | R:33 G:0 B:148    |
| J. Winter Blue  | R:0 G:0 B:140     |
| Jade            | R:0 G:181 B:165   |
| JAS Green       | R:86 G:222 B:0    |
| Med Yellow      | R:255 G:247 B:0   |
| Oklahoma Yellow | R:255 G:211 B:0   |
| Bastard Pink    | R:255 G:115 B:107 |
| Grass Green     | R:0 G:109 B:44    |
| Royal Purple    | R:40 G:0 B:123    |

{% hint style="info" %}
It helps when all of your LEDs have the same wavelength of colors in them. If one set has a darker red or blue you'll get different colors out of those on the same values.
{% endhint %}

## **State**

![States row with its ... button](<../../../../.gitbook/assets/layout-states-row.png>)

This setting is used to specify the State definitions of a model. Functionality has been covered in the State Effect section.

{% content-ref url="../../../../effects/off/state.md" %}
[state.md](../../../../effects/off/state.md)
{% endcontent-ref %}

## Sub-Models

![SubModels row with its ... button](<../../../../.gitbook/assets/layout-submodels-row.png>)

This setting is used to specify parts of a model to be controlled as if it were its own model. This is used for example if you have a wire frame with 2 arm positions you then can sub model those and control them without the need for adding a 2nd or 3rd model.

Click the **...** button to edit the submodels.

![SubModels tab of the Model Definitions window](<../../../../.gitbook/assets/layout-submodels-empty.png>)

You will find the sub-model listed as parent model name/sub model name. This can be added to groupings and added to sequencing as a stand alone model.

See the SubModels section for more info.

{% content-ref url="../../sub-models.md" %}
[sub-models.md](../../sub-models.md)
{% endcontent-ref %}

## Aliases

Other names for the model. They are used to match it when a sequence calls it something else, for example when you import effects. Click the **...** button to add, edit or delete them.

## In Model Groups and In Model Set

These rows show which groups and which set the model belongs to. They can't be changed here.

## **Controller connection**

The Controller Connection settings are used for the upload to the controller on the **Controllers** page of the Layout tab. **Port** specifies which output of the controller is being used by this model. **Protocol** is the pixel type or serial type. If a serial protocol is set, i.e. DMX, the Port setting sets which DMX port is used on the controller. If the protocol is set to a pixel protocol, i.e. ws2811, the Port setting sets which pixel output is used on the controller board. A red Port or Protocol row means that it still has to be set.

The additional settings (null pixels, brightness, gamma, color order, etc.) will override the setting in the controller if ticked. Not all controllers support all settings and some controllers only support one setting per controller port. Only the rows that the chosen controller supports are shown.

![Controller Connection of a model on a ws2811 port](<../../../../.gitbook/assets/layout-controller-connection.png>)

| Option                          | Description                                                                                                     |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Port**                        | The output of the controller that the model is connected to.                                                    |
| **Use Smart Remote**            | Tick when the model is connected to a smart remote receiver. Then set its type and letter in **Smart Remote Type** and **Smart Remote**. |
| **Max Cascade Remotes**         | How many smart remotes the strings of the model spread over.                                                    |
| **Cascade On Port**             | On: the strings go to 1A, 1B, 1C and so on. Off: they go to 1A, 2A, 3A, 4A, 1B and so on.                       |
| **Protocol**                    | The type of pixel or serial protocol.                                                                           |
| **Channel**                     | For serial protocols, such as **DMX Channel**: the first channel of the model on the port (1 to 512 for DMX).   |
| **Speed** | For serial protocols that can run at more than one speed. |
| **Unit ID**, **Start Pixel** | For the LOR enhanced protocols, instead of a channel: the unit and the pixel on it where the model starts. Tick **340 Pixels Per Port** if the ports of the controller are set that way. |
| **String Unit IDs** | For the LOR enhanced protocols, on a model with more than one string: the unit ID that each string is on, in string order. Read-only. A string that continues on another unit shows that ID after a **+**. |
| **Set Start Null Pixels**       | Pixels at the start of the string that are skipped (0 to 100).                                                  |
| **Set End Null Pixels**         | Pixels at the end of the string that are skipped (0 to 100).                                                    |
| **Set Brightness**              | Brightness of the string, set in the controller (0 to 100).                                                     |
| **Set Gamma**                   | Gamma of the string, set in the controller (0.1 to 5.0).                                                        |
| **Set Color Order**             | The order of red, green and blue in the pixels.                                                                 |
| **Set Pixel Direction**         | **Forward** or **Reverse**.                                                                                     |
| **Set Group Count**             | How many pixels act as one (1 to 500).                                                                          |
| **Set Zig Zag**                 | Changes the direction after this number of pixels (0 to 1000).                                                  |
| **Set Smart Ts**                | The number of smart Ts (0 to 20).                                                                               |

Upload to the controller is covered under [Controllers](../../../chapter-four-set-up/README.md).

{% hint style="info" %}
To set the port without typing, right-click the model on the layout and choose **Wire to Closest Controller with Open Port**.
{% endhint %}

## String properties

#### String Type

The String Type enables you to set or change the ‘RGB’ orientation of your nodes.

The first six options in the table below are used for pixels - the color order can also be set in the hardware controller. Dumb pixels are set to either 3 Channel RGB or 4 channel RGB and single “A/C” or store bought fairy lights are set to single channel.

![String Type row with its list of types open](<../../../../.gitbook/assets/layout-string-type-list.png>)

<table data-full-width="false"><thead><tr><th>Type</th><th width="312">Option</th><th>Channels</th></tr></thead><tbody><tr><td>RGB, RBG, GBR, GRB, BRG, BGR Nodes</td><td>3 Color Pixel Strings. Standard WS2811 Bullet Type Pixels</td><td>3 Channels per Node(Pixel)</td></tr><tr><td>Node Single Color</td><td>Single Color Pixel Strings</td><td>1 Channel per Node(Pixel)</td></tr><tr><td>3 Channel RGB</td><td>3 Channel 'Dumb' RGB Strings or RGB Flood Lights</td><td>3 Channels per String</td></tr><tr><td>4 Channel RGBW/WRGB</td><td>4 Channel 'Dumb' RGBW Strings or RGBW Flood Lights</td><td>4 Channels per String</td></tr><tr><td>Strobes</td><td>Single Channel Strobe Bulb, Flashes every 7th frame of sequence</td><td>1 Channel per String</td></tr><tr><td>Single Color</td><td>Single Color String of Lights, Ex: LED/Incandescent Strings. String responds to that color in the Sequencer.</td><td>1 Channel per String</td></tr><tr><td>Single Color Intensity</td><td>Single Strand String of Lights, Ex: LED/Incandescent Strings. String responds to ANY color in the Sequencer.</td><td>1 Channel per String</td></tr><tr><td>Superstring</td><td>Multiple Single Color Strings of Lights. Strings respond to the colors in the Sequencer.</td><td>1 Channel per Color, per String</td></tr><tr><td>RGBW Nodes, WRGB Nodes and the other orders with W</td><td>RGB and White Color Pixels</td><td>4 Channels per Node(Pixel)</td></tr><tr><td>RGBWW Nodes</td><td>RGB, Cool White, Warm White Color Pixels</td><td>5 Channels per Node(Pixel)</td></tr></tbody></table>

#### Color

The Color setting is used for Single Color/Node Single Color String types to define which color the string responds to. If set to White, then it lights only when White is on in the sequence. If set to, say, Red, then it will light if Red is on (which is 255,0,0) or if White is on (because White sets 255,255,255 on).

For a **Superstring**, set the number of colors in **Colors** (1 to 32), then each color in the rows below.

#### RGBW Color Handling

For string types with a white channel, this sets how the white is used.

{% tabs %}
{% tab title="R=G=B -> W" %}
If the RGB color values are all equal ( R == B == G ), the White Channel is used and the RGB channels are off.
{% endtab %}

{% tab title="RGB Only" %}
The RGB color channels are used and the White Channel is off.
{% endtab %}

{% tab title="White Only" %}
The White channel is used when the RGB color values are all equal, and the RGB color channels are off.
{% endtab %}

{% tab title="Advanced" %}
The white part of the color is calculated and sent to the White Channel. The RGB channels are reduced by the same amount.
{% endtab %}

{% tab title="White On All" %}
If the RGB color values are all equal ( R == B == G ), the White Channel is used and the RGB channels are on as well.
{% endtab %}
{% endtabs %}

## Appearance

The Appearance setting is used to determine how a particular element is displayed when viewed in the Layout, House Preview and Model windows. By increasing the Pixel Size, the appearance of the element (a flood or any other small element) can be made to display a bigger size. The Transparency and Black Transparency values can be used to adjust how opaque or transparent the element is on the display. If the **Active** option is unchecked the model will not be shown in the layout screen.

| Option                 | Description                                                                                  |
| ---------------------- | -------------------------------------------------------------------------------------------- |
| **Active**             | Shows the model in the layout.                                                               |
| **Pixel Size**         | How large each light is drawn (1 to 300, 1 to 100 on the iPad).                              |
| **Pixel Style**        | **Square**, **Smooth**, **Solid Circle** or **Blended Circle**.                              |
| **Transparency**       | How see-through the lights are (0 to 100).                                                   |
| **Black Transparency** | How see-through lights that are off are (0 to 100). Use it when dark lights hide what is behind them. |
| **Tag Color**          | A color to recognize the model by.                                                           |

![Appearance settings with the Tag Color set to red](<../../../../.gitbook/assets/Screen Shot 2021-08-13 at 2.23.04 PM.png>)

Tag Color adds a color indicator before the model name in the Sequencer tab.

![Red tag before the name of the Tree model in the Sequencer](<../../../../.gitbook/assets/Screen Shot 2021-08-13 at 2.29.31 PM.png>)

## **Size/Location**

The size/location settings describe where on the Layout screen a model has been placed, and its size. **X**, **Y** and **Z** are the center point of the model, **ScaleX**, **ScaleY** and **ScaleZ** its size, and **RotateX**, **RotateY** and **RotateZ** its angle (-180 to 180). Models that are drawn between two points, such as lines and arches, have the position of both ends (**X1** to **Z2**) instead. If a model is locked it cannot be moved. Locked models will have red handles in the layout window.

![Size/Location settings of a model](<../../../../.gitbook/assets/Screen Shot 2021-08-13 at 2.24.44 PM.png>)

If the layout has a ruler, a **Dimensions** section shows the real size of the model, and you can type it there.

These values "auto adjust" as you move or change the size and orientation of the model image and normally do not have to be manually set or adjusted. A model can be locked and unlocked with the right click menu.

![Lock and Unlock in the right-click menu of a model](<../../../../.gitbook/assets/layout-lock-menu.png>)

![Locked tree with red handles](<../../../../.gitbook/assets/Screen Shot 2021-08-13 at 2.31.59 PM.png>)

{% hint style="success" %}
In the event that the model has ‘disappeared’ from the screen or has shrunk or is hidden behind another model, then adjusting these values to a larger value can help to locate the model after which the model image can be adjusted as usual.
{% endhint %}
