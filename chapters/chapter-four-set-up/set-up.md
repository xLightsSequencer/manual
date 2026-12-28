# Controllers

## **Controllers**

![The main tabs of xLights, Layout and Sequencer, with Layout selected](<../../.gitbook/assets/controllers-main-tabs.png>)

The **Controllers** page is where you define your controllers and their settings. It is in the **Models and Controllers** pane of the **Layout** tab, next to **Models** and **Groups**.

![The Layout tab with the Controllers page in front, seven controllers in the list and the settings for all controllers below it](<../../.gitbook/assets/controllers-page-main-window.png>)

{% hint style="info" %}
**iPad:** Choose **Tools > Edit Layout…** and tap **Controllers**.
{% endhint %}

From top to bottom, the page has:

| Part | What it is for |
| --- | --- |
| **Add** | Adds a controller. A menu asks for the type. |
| **Discover** | Looks for controllers on your network. |
| **FPP Connect** | Opens [FPP Connect](../chapter-five-menus/tools/fpp-connect.md), to upload sequences and settings to Falcon Players. |
| **Filter controllers...** | Type a few letters to show only the matching controllers. |
| **Show All Info** | Shows every column for every controller in a larger window. |
| The list | Your controllers. Open a controller to see its ports, and a port to see its models. |
| Status light and buttons | **Visualise**, **Upload Input**, **Upload Output**, **Open** and **Open Proxy**, for the selected controller. With the normal settings **Upload Input** is hidden, because **Upload Output** uploads both. **Open Proxy** only shows if an FPP proxy is set. See [Controller Buttons](lighting-networks/README.md#controller-buttons). |
| Settings | The settings of the selected controller, or the settings for all controllers when none is selected. |

[Controllers Settings](lighting-networks/) explains each part.

The show folder is not set on this page. Click the name of the show folder in the bar below the layout preview, see [Show Directory](directories.md).

{% hint style="info" %}
If the **Save** button in the bar below the layout preview is red, there are unsaved changes. This one button saves the models and the controllers together. On the iPad, the save button of the layout editor has an orange dot while there are unsaved changes.
{% endhint %}

### Settings for All Controllers

When no controller is selected, the page shows the settings that apply to all controllers:

| Option | Description |
| --- | --- |
| **Controller Sync** | Sends a sync packet at the end of each frame, so that all controllers change at the same moment. It works with E1.31, ArtNet, DDP and ZCPP, and only if your controllers support it. |
| **E1.31 Sync Universe** | The universe used for the E1.31 sync packets (0 to 64000). With 0, no E1.31 sync is sent. Shown only while **Controller Sync** is ticked. |
| **Max Duplicate Frames To Suppress** | How many identical frames in a row may be left out before a frame is sent again (0 to 1000). It is used for controllers with **Suppress Duplicate Frames** ticked. |
| **Global Force Local IP** | If this computer has more than one network connection, the one to send the data from. |
| **Global FPP Proxy** | The address of an FPP that passes the data on to your controllers. It is used for every controller that has no proxy of its own. |

On the iPad these are called **Global Output Settings**. They also show when no controller is selected.
