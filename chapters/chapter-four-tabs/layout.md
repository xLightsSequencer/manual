# Layout

## Layout

![The two main tabs of xLights, Layout and Sequencer, with Layout selected](<../../.gitbook/assets/layout-main-tabs.png>)

The layout tab displays a full preview of your show and provides a view of how all the models will appear. In addition you can:

* Define new Models or change existing Model definitions.
* Define new Model Groups or change existing Model Group definitions.
* Select which Models or Model Groups are displayed on the Layout.
* Select and adjust the layout background.
* Specify, position and adjust the model size, orientation and location on the layout.
* Check whether any models have overlapping channels.
* Review or change the detailed characteristics of a model’s attributes
* Create Additional Preview layout windows
* Assign Models to one or more Preview Layouts
* Assign Models to Specific Controller Connection
* Assign the Model Start Channels

![The Layout tab with the model list and properties on the left, and the house with its models in the preview](<../../.gitbook/assets/layout-tab-overview.png>)

{% hint style="info" %}
**iPad:** Choose **Tools > Edit Layout…**. The **Edit Layout** window has its lists (**Models**, **Groups**, **Objects**, **Controllers**) and the properties at the side, and buttons for adding models and changing the view on top of the preview. See [Layout Editor on the iPad](../chapter-seven-ipad/layout-editor.md).
{% endhint %}

## Starting With an Empty Show

While your show has no models and no background picture, the preview shows a **Set up your show** card with three steps:

1. **Add a photo of your house**: click **Choose photo...**.
2. **Add your props**: click **Add model** and choose a model type, then drag in the preview to draw it.
3. **Make a sequence**: click **New sequence...**.

You can set up controllers later. To get rid of the card and see the empty preview with its menu, right-click the card.

When you click a model button, a line above the preview tells you what to do next. Most models are drawn by dragging. For a Poly Line, click each point, then double-click or press **Enter** or **Esc** to finish. For other models, press **Esc** before you start drawing to put the model button away.

## The Lists

| Page | What it lists |
| --- | --- |
| **Models** | The models of the preview you chose, with their submodels below them. Set **Preview** to **All Models** to see every model. |
| **Groups** | The model groups of the preview you chose. |
| **Controllers** | Your controllers. See [Lighting Networks](../chapter-four-set-up/lighting-networks/README.md). |
| **3D Objects** | Pictures, grids, terrain and meshes. Shown only while **3D** is ticked. See [Objects](objects.md). |

The **Models** and **Groups** lists also have the columns **Start Chan**, **End Chan** and **Ctrlr Conn** (where the model is connected). Right-click a column heading to choose the columns you see. A model that is not active is shown with its name between `<` and `>`.

Click a model in the list or in the preview to see its properties below the list. Right-click it for everything you can do with it.

To jump to a model by its first letter, click any model in the list, press **Ctrl+F** (**Cmd+F** on a Mac), then the letter. Press them again to go to the next match. **Ctrl+Shift+F** (**Cmd+Shift+F** on a Mac), then a letter, looks through the submodels too.

## The Bottom Bar

| Control | Description |
| --- | --- |
| Folder button | Opens another show folder. The name beside it is the folder that is open now. |
| **Save** | Saves the layout. |
| **3D** | Switches the preview between 2D and 3D. |
| **Overlap checks enabled** | When ticked, selecting a model also colors the models that use any of the same channels. Use it to find two props that were given the same channels by mistake. |

The overlap color is red unless you changed **Model Overlap** in [Color Manager](../chapter-five-menus/file/settings/color-manager.md).

{% hint style="info" %}
**iPad:** There is no bottom bar. The save button is at the top left of the preview, and **2D** and **3D** are in the view controls at the right.
{% endhint %}

## Show Names and Start Channels

You can make a picture of your layout with the name of each model and where it is connected. This makes it easy to confirm at a glance how models are addressed without opening each model's properties, and it is a handy sheet to take outside when you set up.

Right-click the preview and choose **Print Layout Image...**.

![The Print Layout dialog with a picture of the layout and the name and controller port of each model](<../../.gitbook/assets/layout-print-dialog.png>)

| Option | Description |
| --- | --- |
| **Preview** | The preview to print, or **All Models**. |
| **Resolution** | **Same as Layout tab**, **1280 x 720 (HD)**, **1920 x 1080 (Full HD)**, **2560 x 1440 (QHD)**, **3840 x 2160 (4K UHD)** or **Custom**. |
| **Width**, **Height** | The size in pixels for **Custom** (16 to 7680 wide, 16 to 4320 high). |
| **White background (saves ink)** | Prints on white in place of the dark preview (default on). |
| **Show model names** | Writes the name of each model on it (default off). |
| **Show controllers and ports** | Writes the controller and port on each model. Models without a controller show their start channel (default off). |
| **Text size** | Size of the labels (4 to 72 points, default 8). |
| **Text color** | Color of the labels (default black). |

Click **Print...** to print it. If you only want a picture file, right-click the preview and choose **Save Layout Image**, which saves a .jpg or .png.

{% hint style="info" %}
**iPad:** There is no Print Layout or Save Layout Image. Use the desktop app to make this sheet.
{% endhint %}

## Filter the Model List

The filter boxes above the lists (**Filter models...**, **Filter groups...** and **Filter controllers...**) narrow a long list as you type.

* Type one or more parts of the name in any order, in capitals or not. Spaces and underscores don't matter: `all house` finds `grp_all_house_display`.
* Use `*` for any text and `?` for any one character: `grp_*_house`.
* Put a regular expression between slashes: `/^Arch [0-9]$/`.

Click the **x** in the box to see the whole list again.

![The Models list with a few letters typed in the filter box and only the matching models shown](<../../.gitbook/assets/layout-filter-models.png>)

{% hint style="info" %}
**iPad:** The **Filter** box under the **Models**, **Groups**, **Objects** and **Controllers** buttons finds names that contain the text exactly as you type it, in capitals or not. It has no wildcards.
{% endhint %}

## Docking and Floating Panels

The Layout tab panels (the model list and the model properties) are dockable and floatable. You can drag a panel by its title bar out of its default position to float it as a separate window, or re-dock it in the Layout tab. This is useful on multi-monitor setups or when you want more room for the preview.

Choose **View > Windows > Dock All** to put floating panels back. When you start xLights, both panels are always docked.

{% hint style="info" %}
**iPad:** The panels of the **Edit Layout** window can't be floated.
{% endhint %}

## Edit Display Elements

Which models, groups and timing tracks you see while sequencing is set in the Sequencer tab, not in the Layout tab. See [Views](../chapter-four-sequencer/views.md).

## Replace Model

Use this when you have made or downloaded a better version of a model and want it in place of one or more old ones.

1. Select the **new** model. Select only this one.
2. Right-click it and choose **Replace Model(s) With This Model...**.
3. Tick each model it must replace. The list has the models of the preview you are looking at. Type in **Filter by name** to shorten the list, or tick **Select all models in the list**.
4. Choose what to keep, then click the **Replace** button. It shows how many models will be replaced.

![The Replace Models dialog with Window Left and Window Right ticked and the choices of what to keep](<../../.gitbook/assets/layout-replace-models-dialog.png>)

Each ticked model is replaced with a copy of the new model.

| Option | Description |
| --- | --- |
| **Start channel and controller settings** | Keeps the channels and the controller connection of the replaced model (default on). |
| **Position and size** | Keeps the place and size of the replaced model (default on). |
| **Submodels** | Keeps the submodels of the replaced model in place of those of the new one (default off). |
| **Put the copy in** | **The groups of the replaced model** (default), **The groups of the copied model** or **The groups of both models**. |

Models that come from a base show folder are shown gray with a link icon. You can't replace them here.

{% hint style="info" %}
**iPad:** Select the new model and tap the button with two arrows in a circle in the bar near it. Tick the models to replace, choose what to keep and tap **Replace**. The options are the same, with slightly different names.
{% endhint %}

## The Preview Menu

Right-click an empty part of the preview for the things that concern the whole layout.

| Menu item | Description |
| --- | --- |
| **Rename this Preview**, **Delete this Preview** | Only for a preview you created. See [Editing Layout Preview](editing-layout-preview.md). |
| **Save Layout Image** | Saves the preview as a .jpg or .png. |
| **Print Layout Image...** | Prints the layout, with labels if you like. See [Show Names and Start Channels](layout.md#show-names-and-start-channels). |
| **Import Previews/Models/Groups/Viewpoints** | Copies them from another show. Choose the `xlights_rgbeffects.xml` file of that show, then tick what you want. |
| **Import LOR S5 Models/Groups** | Reads the props and groups of a Light-O-Rama S5 preview. |
| **Export Layout As DXF** | Saves the current preview as a drawing for a CAD program. |
| **Reset** | Puts the zoom and position of the view back, and in 3D the angle too. |
| **Show View Cube**, **Orthographic View**, **Show Orthographic Grid** | 3D only. See [Looking Around in 3D](layout-preview.md#looking-around-in-3d). |
| **Snap to Models**, **Snap to Grid** | See [Snapping](moving-model-objects.md#snapping). |
| **Set Current ViewPoint as Default**, **Restore Default ViewPoint**, **Save Current ViewPoint**, **Load ViewPoint**, **Delete ViewPoint** | See [Viewpoints](layout-preview.md#viewpoints). |
| **Show Models Not On Controller** | Colors the models that have no controller. Only while the **Controllers** page is open. |

{% hint style="info" %}
**iPad:** There is no such menu. Use the import button at the right of the preview to copy models, groups and viewpoints from another show, **View** for the viewpoints, and **Snap** and **Align** for snapping. Importing an LOR S5 preview and exporting the layout as DXF are only in the desktop app.
{% endhint %}

## Keyboard Shortcuts

| Windows and Linux | Mac | Function |
| --- | --- | --- |
| **F** | **F** | Zooms to the selected models, or to the whole layout when nothing is selected |
| **Ctrl+S** | **Cmd+S** | Saves the layout |
| **Ctrl+A** | **Cmd+A** | Selects all models |
| **Ctrl+C**, **Ctrl+X**, **Ctrl+V** | **Cmd+C**, **Cmd+X**, **Cmd+V** | Copy, cut, paste |
| **Ctrl+Z** | **Cmd+Z** | Undo |
| **Delete** | **Delete** | Deletes the selected models |
| **Ctrl+G** | **Cmd+G** | Makes a group of the selected models |
| **Ctrl+L**, **Ctrl+U** | **Cmd+L**, **Cmd+U** | Lock, unlock |
| Arrow keys | Arrow keys | Move the selected models. See [Moving Model/Objects](moving-model-objects.md). |
| **Esc** | **Esc** | Puts the model button away, or finishes a Poly Line you are drawing |

Aligning, distributing, flipping, the wiring view and other commands have no key at first. You can give them one in **File > Key bindings**.

{% hint style="info" %}
**iPad:** With a keyboard attached, the arrow keys, **Cmd+C**, **Cmd+X** and **Cmd+V** work in the **Edit Layout** window. To undo, tap the undo button.
{% endhint %}
