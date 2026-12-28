# Controllers, Testing and Playback on the iPad

The iPad sends to your lights over the network, like xLights on a computer does. It cannot use USB, serial or DMX dongles.

Before you start:

* Connect the iPad to the same network as your controllers.
* Allow **Local Network** when iPadOS asks. You can change it later in the iPadOS **Settings** app, on the page for xLights.

## Set Up Controllers

Choose **Tools > Edit Layout...** and tap **Controllers**.

![The Controllers list with an FPP controller selected and its properties below the list](<../../.gitbook/assets/ipad-controllers.png>)

### Add Controllers

Tap **+**.

| Choice          | What it does                                                                                       |
| --------------- | -------------------------------------------------------------------------------------------------- |
| **Discover...** | Looks for controllers on your network and offers to add them. It usually takes 5 to 10 seconds.    |
| **Ethernet**    | Adds a network controller that you set up by hand                                                  |
| **Serial**      | Adds a USB or serial controller. You can edit it, but it only works from a computer.               |
| **Null**        | Adds a [NULL controller](../chapter-four-set-up/lighting-networks/null-controller.md)              |

Discovery finds FPP, WLED, Art-Net, Twinkly, Pixlite and DDP devices. If yours is not found, add it with **Ethernet** and enter its IP address.

Select a controller to change its properties. They have the same names as on the desktop. See [Ethernet Controller](../chapter-four-set-up/lighting-networks/ethernet-controller.md). With no controller selected, you see the settings that apply to all controllers.

If you have flame, spark or CO2 machines, **Enable SFX Output** is one of these settings. It is off to begin with, so the iPad does not fire them.

You cannot change controllers while **Output to Lights** is on.

### Work with the List

* Tap the dot to check a controller. It is gray until you do. Green means it answered. Red means it did not. Orange means that it cannot be checked.
* Drag to change the order. The order can change start channels.
* Swipe to delete.
* Touch and hold for more, such as **Open** for its web page, or to make it inactive. **Open**, **Upload** and **Visualize** are also buttons above the properties of the selected controller.

Save when you are done. See [Undo and Save](layout-editor.md#undo-and-save).

### Upload to a Controller

A green shield marks a controller with open source firmware, such as an FPP, a cape that runs on FPP, or a WLED controller. The iPad can send the setup to these.

1. Touch and hold the controller.
2. Choose **Upload**.

To upload to all of them, tap **+** and choose **Upload All...**.

{% hint style="warning" %}
The iPad cannot upload to controllers with closed firmware, such as Falcon, Advatek, SanDevices and HinksPix. Use xLights on a computer, or set the ports on the controller's own web page. Once a controller is set up, the iPad can still send lights to it.
{% endhint %}

### Visualize

**Visualize** shows which model is on which port. It is available for the controllers with a green shield. Touch and hold the controller and choose **Visualize**.

![The Visualize screen with models on the ports of a controller and the available models beside them](<../../.gitbook/assets/ipad-visualize.png>)

* Drag a model from **Available Models** to a port.
* Turn on **Unassigned only** to see only the models that still need a port.
* Touch and hold a model on a port for more choices, such as **Move to Port...**, **Set Smart Remote...** and **Set Start Channel...**.
* Tap the name of a port for **Set Protocol...**, **Move All Models To Port...** and **Remove All Models From Port**.

The desktop version is described in [Controller Visualizer](../chapter-four-set-up/lighting-networks/controller-visualizer.md).

## Test Lights

Choose **Tools > Test Lights...**. No sequence has to be open. This is the quickest way to check a prop while you stand next to it.

![The Test Lights sheet with a model selected and a chase pattern chosen](<../../.gitbook/assets/ipad-test-lights.png>)

1. Choose **Models**, **Groups**, **Outputs** or **Controllers**.
2. Select what you want to test. Use **Filter** to find it.
3. Tap a pattern. Models have **Standard**, **RGB** and **RGB Cycle** patterns, such as **Chase**, **Twinkle 10%** and **R-G-B**. Controllers have **Cycle Ports** and **Pixel Count Blocks**.
4. Tap **Start Output**. Change the speed, the brightness or the colors while it runs.
5. Tap **Stop Output** when you are done.

On **RGB Cycle**, **Mark every 50th pixel** helps you count pixels.

Tap the button at the top left and choose **Save Selection...** to keep a selection that you test often. It is saved with the show, so the desktop [Test](../chapter-five-menus/tools/test.md) window has it too.

## Play to Your Lights

![The sequencer toolbar with a red box around the light bulb, which is on, and the sequence playing](<../../.gitbook/assets/ipad-output-to-lights.png>)

1. Open the sequence and let it finish rendering.
2. Tap the light bulb. It turns yellow.
3. Tap play.

If the app says that it could not reach any controllers, check that the iPad is on the same network.

{% hint style="warning" %}
Stay in the app. When you switch to another app, playback pauses, rendering stops and **Output to Lights** turns off. Tap the light bulb again when you come back. Do not run your show from the iPad. Send it to an FPP or another player that runs on its own.
{% endhint %}

The screen stays awake while the app plays, renders, exports or uploads.

## Batch Render

**Batch Render** renders several sequences and writes an .fseq file for each. Close the open sequence, then tap the stacked squares at the top right of the sequence list.

1. Select the sequences. **Out of date only** hides the ones that do not need it. **Include subfolders** adds sequences from folders inside the show folder.
2. Tap the render button at the bottom. It shows how many you chose, for example **Render 3 selected**.
3. Keep the app in front until it is done.

This always writes the .fseq files, whatever **Save FSEQ on save** is set to.

## Send Sequences to an FPP

**Tools > FPP Connect...** copies your rendered sequences to one or more Falcon Players.

1. Render the sequences first with **Batch Render**. A sequence without an .fseq file cannot be sent.
2. Choose **Tools > FPP Connect...**.
3. Select your player. If it is missing, tap **Re-Discover** or **Add FPP by IP...**, and check that **Only Show Configured FPPs** is off.
4. Open the row of the player and set what to send to it.
5. Select the sequences.
6. Tap the upload button at the bottom, for example **Upload 2 to 1 FPP**. Keep the app in front until it is done.

If the app shows **Outdated Models on FPP**, choose **Upload Models** to send the current list of models, or **Leave As Is**.

| Setting for each FPP                  | What it does                                                                                       |
| ------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **Media (MP3 / MP4 / WAV)**           | Also sends the music or video                                                                      |
| **Pixel Hat / Cape Outputs**          | Sends the port setup of the cape. It shows only when the FPP has one.                              |
| **Add Show Proxies**                  | Sets up the FPP as a proxy to the controllers behind it                                            |
| **Models**                            | Sends the list of models: **None**, **All Models** or **Local Models Only**                        |
| **UDP Out**                           | Sets up the FPP to send to your other controllers: **None**, **All Controllers** or **Proxied Only** |
| **Playlist**                          | Adds the sequences to a playlist on the FPP, or makes a new one                                    |

{% hint style="info" %}
Everything in this table is off the first time. For a player that runs your show, turn on **Media (MP3 / MP4 / WAV)** so that it gets the music.
{% endhint %}

After the upload, use the web page of the FPP to schedule the show.

See [FPP Connect](../chapter-five-menus/tools/fpp-connect.md) for the desktop version.
