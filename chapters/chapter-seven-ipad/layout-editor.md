# Layout Editor on the iPad

The Layout Editor is where you add, move and set up models, groups, objects and controllers. It does the work of the desktop [Layout](../chapter-four-tabs/README.md) tab, with its [Controllers](../chapter-four-set-up/README.md) page.

Choose a show folder first. Then swipe down from the top of the screen and choose **Tools > Edit Layout...**. The editor opens in its own window, so you can keep the sequencer open.

![The Layout Editor in 3D with a model selected and its properties in the sidebar](<../../.gitbook/assets/ipad-layout-editor.png>)

## Find Your Way Around

The sidebar has four tabs: **Models**, **Groups**, **Objects** and **Controllers**. The list is at the top. The properties of what you select are below it. Drag the bar between them to give one more room. Type in the filter box to shorten the list.

The buttons at the top left of the canvas are:

* The preview to show, if your show has more than one
* Undo
* Save. An orange dot means you have unsaved changes.

The buttons at the top right are, from top to bottom:

| Button                         | What it does                                                                                 |
| ------------------------------ | -------------------------------------------------------------------------------------------- |
| Plus                           | Adds a model                                                                                 |
| Arrow into a stack             | Imports a model from a file                                                                  |
| Arrow into a filled stack      | Imports models from another show                                                             |
| Cloud with an arrow            | **Download Model**, from the vendor catalog                                                  |
| Circle with a check mark       | Turns selecting several models on or off                                                     |
| Sliders                        | Shows or hides the view controls                                                             |
| Target                         | Tap a pixel in the preview to see its model, node, channel, controller and port              |

## Add a Model

![The list of model types that opens when you tap the plus button](<../../.gitbook/assets/ipad-add-model.png>)

1. Tap the plus button.
2. Choose a type.
3. Tap the canvas where you want the model, or drag to draw it at the size you want.
4. Set its size, strings and lights in the properties.

For a **Poly Line**, tap once for each point and then tap **Done**.

Most types are the same as on the desktop, and each has its own page under [Models](../chapter-four-tabs/models/README.md). **MultiPoint** is only in the iPad list, and **Label** is only on the desktop. You cannot add a new Wreath, but wreaths that are already in your show work.

### Use a Model That Someone Else Made

* **From a vendor**: tap the cloud button, find the vendor and the prop, and choose the wiring you want. Then tap the canvas to place it. This needs an internet connection.
* **From a file**: tap the import button and choose an .xmodel, .gdtf, .lff or .lpf file. Then tap the canvas.
* **From another show**: tap the filled import button and choose the xlights_rgbeffects.xml file of the other show. Then choose the models, groups and viewpoints you want.

To share one of your models, touch and hold it in the **Models** list and choose **Export as .xmodel...**.

## Look Around

| Gesture                              | In 2D              | In 3D                           |
| ------------------------------------ | ------------------ | ------------------------------- |
| Drag one finger on an empty spot     | Moves the view     | Turns the view                  |
| Drag two fingers                     | Moves the view     | Moves the view                  |
| Pinch                                | Zooms              | Zooms                           |
| Double-tap                           | Resets the view    | Resets the view                 |

The view controls switch between 2D and 3D, fit everything or the selected model on the screen, and show or hide the grid and the objects. **Handles** makes the handles larger, which helps with fingers. In 3D, tap a side of the cube to look from that side.

While you drag a model, **Snap** moves it in steps of the grid and **Align** lines it up with models near it.

Save a camera position with **Save Current View As...** in the **View** menu of the view controls.

## Move and Change Models

| To do this                 | Do this                                                                                              |
| -------------------------- | ---------------------------------------------------------------------------------------------------- |
| Select a model             | Tap it, on the canvas or in the list                                                                 |
| Move it                    | Select it, then drag it                                                                              |
| Resize it                  | Pinch with both fingers on the selected model, or choose **Scale** and drag a handle                 |
| Rotate it                  | Twist with two fingers on the selected model, or choose **Rotate** and drag a handle                 |
| Move in one direction only | Tap **X**, **Y** or **Z** in the toolbar at the bottom. **Free** goes back to normal.                |
| Move a small step          | Press an arrow key on a keyboard                                                                     |
| Select several             | Tap the circle with the check mark, then tap each one. Or hold two fingers still, then drag a box.   |
| Change a line              | Touch and hold a point or a section of it. You can add or delete a point, or add or remove a curve.  |

When a model is selected, a small bar has buttons to lock it, duplicate it, swap its start and end, use it to replace other models, and delete it. Lock a model when it is where you want it, so that you cannot move it by mistake.

When several are selected, the bar changes. It can align, space out, resize, flip, rotate, duplicate and group them.

{% hint style="info" %}
With an Apple Pencil, double-tap the pencil to switch between **Move**, **Scale** and **Rotate**. Squeeze it to undo.
{% endhint %}

## Properties, Groups, Submodels, Faces and States

Select a model and scroll through the properties below the list. They have the same names as on the desktop. See [Model Settings](../chapter-four-tabs/models/model-attribute/README.md).

* **Groups**: tap **+** on the **Groups** tab, or select several models and choose **Group** in the bar. Swipe a group to delete it. See [Model Groups](../chapter-four-tabs/model-groups.md).
* **Submodels**: open them from the properties of the model. See [SubModels](../chapter-four-tabs/sub-models.md).
* **Custom models**: the grid editor opens full screen.
* **Faces and states**: you can edit the definitions, but the editor is a plain list. For a state, type a name under **Add state** and then choose its nodes. Set up a complicated face on a computer.
* **Dimming Curve**: add an entry named **all** for every color, or **red**, **green** and **blue**. Then set its **brightness** and **gamma**.
* **Objects**: you can add objects only in 3D and in the Default preview. See [Objects](../chapter-four-tabs/objects.md).

The iPad cannot print wiring views, save them as pictures, or export models as DXF. Use a computer for those.

## Map from Lights

**Map from lights** uses the camera to find where every pixel of a real prop is, and makes a model from it. Use it for props that have no ready-made model. The lights must be connected to an FPP that the iPad can reach over your network.

![The Connect to Controller step of Map from lights with the address of a controller chosen](<../../.gitbook/assets/ipad-map-from-lights.png>)

1. Tap the plus button and choose **Map from lights...** at the end of the list.
2. **Connect to Controller**: tap **Choose controller** and choose the FPP or **Enter IP manually...**. Then tap **Connect**. Enter its password if it asks for one.
3. **Choose Ports**: choose the ports that the prop is on. Set the number of pixels, any null pixels, and 3 channels for RGB or 4 for RGBW. Then tap **Continue**.
4. **Aim the Camera**: put the iPad on a stand or lean it on something so that it cannot move. Every pixel must be in the picture and in focus. Use moderate room light. If the lights look like big glowing blobs, lower the exposure.
5. Tap **Start Scan** and wait. The lights go through a series of patterns.
6. **Review Mapping**: check the result. If some pixels are missing, use **Capture Another Angle**. If it went wrong, use **Discard & Rescan**.
7. Choose to save it as a custom model or a MultiPoint model, and tap **Use This Mapping**.
8. Tap **Place on Canvas**, then tap the canvas where you want it.

{% hint style="info" %}
On a computer, [Generate Custom Model](../chapter-five-menus/tools/generate-custom-model.md) does a similar job from a video.
{% endhint %}

## Undo and Save

Undo takes back your last change to the layout. It is separate from undo in the sequencer.

Changes are not saved until you tap the save button and choose **Save to xlights_rgbeffects.xml**. The same button has **Discard Changes**, which takes you back to the last saved layout. Your controllers are saved at the same time.

The app also autosaves layout changes while you work. If it closes before you save, it offers the autosave the next time you open the show.
