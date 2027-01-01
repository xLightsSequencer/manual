# Controller Visualizer

## Controller Visualizer

![The Controller Visualiser, with the ports and their models on the left and the list of models on the right](<../../../.gitbook/assets/controllers-visualiser-window.png>)

The Controller Visualizer allows the user to drag and drop models onto the controller ports. All model settings are updated in real time. On the desktop it is called the Controller Visualiser.

To open it, select a controller on the **Controllers** page of the **Layout** tab and click **Visualise**, or double-click the controller. The controller needs a **Vendor** and **Model/Category**, and no other controller may have the same IP address. If the **Auto Layout Models** option is disabled for the controller, some functions are turned off.

{% hint style="info" %}
**iPad:** The screen is a little different, see [On the iPad](#on-the-ipad) at the end of this page.
{% endhint %}

The ports of the controller are on the left, with the models that are connected to them. Depending on the controller there are pixel, serial, PWM, virtual matrix or LED panel ports. The list on the right has the models that you can add.

Hover over a model to display its current settings.

![The settings of a model, shown while the mouse is over it](<../../../.gitbook/assets/image (372).png>)

{% hint style="info" %}
You may see the message **Models Assigned to This Controller** when you open the Visualiser. It means that some models on the ports were not yet assigned to this controller by name. This can change the order of the models on a port, so check the order and correct it if needed.
{% endhint %}

### Model Search

Type part of a model name in the **Filter models...** box at the top of the model list. The list then only shows the models that match, and models on the ports that do not match are dimmed. This is useful when a show has a large number of models.

![The Filter models box above the model list, with a few letters typed in it](<../../../.gitbook/assets/controllers-visualiser-filter.png>)

Tick **Hide models assigned to other controllers** to see only the models that are still free. You can't use it when **Auto Layout Models** is off.

### Base Show Folder Models

Model boxes for models that come from the [base show folder](../directories.md#base-show-folder) display a link icon. This indicates the model is shared from the base show folder rather than defined directly in the current show folder.

![A model box with the link icon of the base show folder](<../../../.gitbook/assets/controllers-visualiser-base-model.png>)

### Size Adjustment Sliders

![The Box size and Font size sliders and the More button](<../../../.gitbook/assets/controllers-visualiser-sliders.png>)

The **Box size** and **Font size** sliders will change the size of the drag and drop boxes and font size.

The **More...** button opens a menu with [Print](#print), [Save As Spreadsheet](#save-as-csv) and [Remove All Models From Controller](#remove-all-models-from-controller). Some controllers also have [Add Serial Adapter Port](#add-serial-adapter-port).

### Status Message Box

The Status Message Box will display errors that are found in the current controller configuration. Fix them before you upload. xLights does not upload to a Falcon controller that has errors.

![The status box with an error about a port that has too many pixels](<../../../.gitbook/assets/controllers-visualiser-status-error.png>)

Lines that start with WARN are warnings, for example when **Auto Layout Models** or **Auto Size** is off, or when many models are not in the list because their **Preview** is set to Unassigned.

### Adding/Moving Models

To add a model, drag a model from the model list on the right to the desired controller port on the left. Drag a model to another place to change the order or the port.

![Before and after: the model Bell in the model list, then on Pixel Port 8](<../../../.gitbook/assets/controllers-visualiser-add-model.gif>)

* After you have dropped one model, double-click another one in the list to add it behind it.
* Drag the label of a port onto another port of the same kind to move all of its models there.

{% hint style="info" %}
If adding a model to a controller port and the wrong number of ports are used, adjust the model string count. Right-click the model and choose **Change String Count**, or change it on the **Models** page of the **Layout** tab.
{% endhint %}

### Removing Model

To remove a model, drag it from the controller port on the left to the model list on the right, or double-click it on the port. Drag the label of a port to the model list to remove all models from that port.

![Before and after: the model Bell on Pixel Port 8, then back in the model list](<../../../.gitbook/assets/controllers-visualiser-remove-model.gif>)

### Keyboard

| Key | What it does |
| --- | --- |
| **Ctrl+A**, **Ctrl+B** and so on (**Cmd** on a Mac) | Sets the smart remote of the model that you dropped last. |
| **Ctrl+Space** | Removes the smart remote of the model that you dropped last. |
| **Shift** + mouse wheel | Scrolls sideways. |
| **Esc** | Closes the Visualiser. |

## Model Right Click Menu

![The menu of a model on a port](<../../../.gitbook/assets/controllers-visualiser-model-menu.png>)

The menu only shows what the controller and the model support. The first items are the same ones as in the **More...** menu.

### Print

**Print...** opens a print preview with the controller model layout of the Visualizer Screen. Choose the **Size on page** or click **Fit to Page**, choose the **Paper** and **Portrait** or **Landscape**, and click **Print...**.

### Save As CSV

**Save As Spreadsheet...** saves the controller model layout to a spreadsheet (.xlsx).

### Remove all models from controller

**Remove All Models From Controller** removes all the models from all the controller ports. xLights asks first. The models stay in the layout.

### Add Serial Adapter Port

**Add Serial Adapter Port...** is for controllers that can use a USB serial adapter that is plugged into the controller itself. Choose the name the adapter has on the controller, and then drag models to the new port. The port is only kept if you put a model on it.

### Change String Count

Change the physical number of strings, i.e. controller ports, a model consumes (1 to 100). When used, xLights will attempt to adjust the Nodes Per String and Strands per String to preserve the original total pixel count of the model. Only works with models that can have more than one string, such as Tree, Matrix and Custom models.

### Smart Remotes

![The Smart Remote menu with None and the letters A to F, Type, Cascade Down Port and Cascaded Remotes](<../../../.gitbook/assets/controllers-visualiser-smart-remote-menu.png>)

#### None/A/B/C/D/E/F

Set the Smart Receiver ID for controllers with smart receivers, such as Falcon, Kulp, FPP and HinksPix. **None** is used for "Dumb" or normal receivers. How many letters there are depends on the controller. HinksPix controllers use numbers, starting with 0.

#### Type

Set the Type of Smart Receiver. V1 "White" Receivers are **falcon\_v1**, "Blue" or "Black" Receivers are **falcon\_v2** or **fpp\_v2**. Some controllers also have **falcon\_v4** and **falcon\_v5**. HinksPix controllers have **hinkspix\_4**, **hinkspix\_16** and **hinkspix\_16ac**. The list shows the types that your controller supports.

![The Type menu of the smart remote](<../../../.gitbook/assets/controllers-visualiser-smart-remote-type.png>)

A smart receiver serves a block of four ports. When you change the type for one model, xLights also changes it for the other models on the same receiver.

#### Cascade Down Port

When enabled, this will change the string order to proceed down the daisy chained receivers on the current "chain" of remotes. This is needed for controllers that don't support 'Virtual Strings' like the HinksPix Pro. It is only there for models with more than one string.

#### Cascade Remotes

**Cascaded Remotes** allows multi-string models to use multiple smart receivers daisy chained together. When it is set to 4, xLights will assign strings to 4 smart receivers chained together.

![4 Cascade Remotes with Cascade Down Port Disabled](../../../.gitbook/assets/2022-08-02\_12h04\_24.png)

![4 Cascade Remotes with Cascade Down Port Enabled](<../../../.gitbook/assets/image (50).png>)

#### Smart Receiver Color

Smart Receivers will display as different colors if set:

| Receiver | Color |
| --- | --- |
| A | Green |
| B | Purple |
| C | Orange |
| D | Light blue |
| E | Pink |
| F | Yellow |

The colors repeat after F: G is green again, and so on.

![Models on a port with smart receivers A, B and C in green, purple and orange](<../../../.gitbook/assets/image (801).png>)

### Set Brightness

Set the Model Brightness (0 to 100).

![The menu of a model with Set Brightness highlighted](<../../../.gitbook/assets/controllers-visualiser-set-brightness.png>)

### Clear Brightness

Clear the Model Brightness. It is only there if the model has a brightness.

![The menu of a model with Clear Brightness highlighted](<../../../.gitbook/assets/controllers-visualiser-clear-brightness.png>)

### Other Pixel Settings

| Menu item | Description |
| --- | --- |
| **Set Gamma** | The gamma of the model. |
| **Set Start Nulls** | The number of unused pixels before the model (0 to 100). |
| **Set End Nulls** | The number of unused pixels after the model (0 to 100). |
| **Set Color Order** | The color order of the pixels, such as RGB or GRB. |
| **Set Group Count** | How many pixels in a row show the same color as one (1 to 500). |

### Serial Models

Models on a serial port, such as DMX fixtures, have these items instead:

| Menu item | Description |
| --- | --- |
| **Set Channel** | The DMX channel where the model starts (1 to 512). For LOR Enhanced it is the unit ID. |
| **Set Channel and Chain** | The same, and also places the models after it on the port, one directly behind the other. |

## Controller Port Right Click Menu

![The menu of a pixel port](<../../../.gitbook/assets/controllers-visualiser-port-menu.png>)

### Set Protocol

Set the Controller Port Protocol. On controllers that can only use one protocol at a time, it is changed for all ports.

![The menu of a port with Set Protocol highlighted](<../../../.gitbook/assets/controllers-visualiser-set-protocol.png>)

On most KulpLights controllers that have two serial ports, each serial port can have its own protocol.

### Set Smart Remote Type

Sets the type of smart receiver for all models on the port. If it says **(All Ports In Block)**, the controller needs the same type on a whole block of ports, and all of them are changed.

### Set Smart Remote ID and Increment

Asks for the ID of the first smart receiver. The first model on the port gets this ID, and each model after it gets the next one.

### Remove Smart Remote

Removes the smart receivers from all models on this port and on the other ports of the same block of four.

### Remove all models from port

**Remove All Models From Port** removes all the models from the selected controller port.

### Move all models to port

**Move All Models To Port** moves all models from the currently selected port to another port.

## On the iPad

In the layout editor, tap **Controllers**, select a controller and tap **Visualize**. This works for controllers with open-source firmware, such as FPP and WLED. They have a green shield in the list.

The ports are on the left. **Available Models** on the right has the models that you can add. Use **Filter…** and **Unassigned only** to make the list shorter.

* Drag a model to a port to add it, and drag it back to remove it.
* Touch and hold a model for its menu: **Go to Model on Canvas**, **Edit Controller Properties…**, **Set Smart Remote…**, **Move to Port…**, **Move to Front**, **Set Start Channel…** and **Remove from Controller**. Brightness, gamma, nulls and the other pixel settings are in **Edit Controller Properties…**.
* Tap the name of a port for **Set Protocol…**, **Set Smart Remote Type…**, **Set Smart Remote ID and Increment…**, **Remove Smart Remote**, **Remove All Models From Port** and **Move All Models To Port…**.
* The share button has **Export as CSV** and **Export as JSON**. The iPad does not print the layout.
