# Layout Preview

## **Layout Previews**

![The Preview list open above the preview, with Default, All Models, Unassigned and Create New Preview](<../../.gitbook/assets/layout-preview-list.png>)

You can select which models you wish to see on your Layout Preview. This is done by first selecting the Preview that you want to be active from the **Preview** list above the preview.

There are three built in preview options: **Default**, **All Models** and **Unassigned**. You also have the ability to [create new previews](editing-layout-preview.md).

| Preview | What it shows |
| --- | --- |
| **Default** | The models of your normal preview. |
| **All Models** | Every model in the show, whatever its preview is. |
| **Unassigned** | Only the models that belong to no preview. Look here if a model seems to be missing. |

{% hint style="info" %}
**iPad:** In **Tools > Edit Layout…**, tap the name at the top left of the preview, or the one above the model list, to choose another preview.
{% endhint %}

### Default

If you only plan on having one preview, which is what most people will have, then this is the one to use.

Select the **Default** preview, which will then display the models where either:

* The **Preview** attribute of the model has been set to **Default** or **All Previews**.
* The model is part of a Model Group where the **Preview** attribute has been set to **Default** or **All Previews**.

![The properties of an Arches model with the Preview row set to Default](<../../.gitbook/assets/layout-model-preview-property.png>)

![The settings of a model group with Preview set to Default](<../../.gitbook/assets/layout-group-preview-setting.png>)

The choices for a model are **Default**, **All Previews**, **Unassigned** and the previews you created. A model set to **All Previews** appears in Default and in each of your own previews.

## Moving the View

| To | Windows and Linux | Mac |
| --- | --- | --- |
| Zoom | Turn the mouse wheel | Turn the mouse wheel. On a trackpad, hold **Cmd** and scroll, or pinch with nothing selected. |
| Move the view in 2D | Drag with the middle button, or hold **Alt** and drag an empty part | Drag with the middle button, or hold **Option** and drag an empty part. On a trackpad, scroll with two fingers. |
| Orbit in 3D | Drag an empty part | Drag an empty part, or scroll with two fingers on a trackpad |
| Move the view in 3D | Drag with the middle button, or hold **Shift** and turn the wheel | Drag with the middle button, or hold **Shift** and scroll |
| Zoom to the selected models | **F** | **F** |

{% hint style="warning" %}
On a Mac trackpad, a pinch while one model is selected resizes that model, and turning two fingers rotates it. Click an empty part of the preview first if you only want to zoom. **Cmd+Z** undoes it.
{% endhint %}

{% hint style="info" %}
**iPad:** Pinch to zoom. If you pinch on the selected model, you resize the model. Drag with one finger on an empty part to move the view in 2D or orbit in 3D. Drag with two fingers to move the view in 3D. The view buttons also have zoom, fit all and fit selected.
{% endhint %}

## Looking Around in 3D

Tick **3D** in the bottom bar to see the layout in 3D.

The cube in the corner of the preview shows which way you are looking.

* Click a face, edge or corner of the cube to look from that side.
* Drag the cube to orbit.
* Hold **Alt** (**Option** on a Mac) and click a face, edge or corner to look from that side and zoom to the selected models as well. If your Linux desktop uses **Alt** for its own windows, hold **Ctrl**.
* Click the label under the cube to change between **Perspective** and **Orthographic**. In orthographic view things do not get smaller with distance, which makes it easier to line models up.

These are also in the right-click menu of the preview: **Show View Cube** (default on), **Orthographic View**, and **Show Orthographic Grid** (default on), which appears only in orthographic view.

{% hint style="info" %}
**iPad:** Tap or drag the cube in the same way. Touch and hold the cube to center and zoom as well. The **Cube**, **Ortho** and **Grid** buttons are in the view controls of the **Edit Layout** window.
{% endhint %}

### Navigation Style

If you are used to another 3D program, you can use its mouse buttons. Set **3D Navigation Style** on the [View page of the Preferences](../chapter-five-menus/file/settings/view.md) (**File > Preferences...**, or the **xLights** menu on a Mac). The wheel zooms in every style. On a Mac, use **Cmd** where the table says **Ctrl**.

| Style | Orbit | Move the view | Zoom |
| --- | --- | --- | --- |
| **xLights** (default) | Left button | Middle button | Wheel |
| **CAD (FreeCAD style)** | Middle and left button, or **Shift** and right button | Middle button, or **Ctrl** and right button | **Ctrl+Shift** and right button |
| **Blender** | Middle button | **Shift** and middle button | **Ctrl** and middle button |
| **SketchUp** | Middle button | **Shift** and middle button | Wheel |
| **Fusion 360** | **Shift** and middle button | Middle button | **Ctrl+Shift** and middle button |

In every style except **xLights**, the left button by itself only selects, so you can't turn the view by accident.

{% hint style="info" %}
**iPad:** There is no 3D Navigation Style setting.
{% endhint %}

## Viewpoints

A viewpoint is a saved position of the view, for example the street, the driveway or a close view of the roof. 2D and 3D have their own list of viewpoints. Right-click an empty part of the preview:

| Menu item | Description |
| --- | --- |
| **Save Current ViewPoint** | Saves the view under a name. |
| **Load ViewPoint** | Goes to a saved viewpoint. |
| **Delete ViewPoint** | Deletes a saved viewpoint after you confirm it. This can't be undone. |
| **Set Current ViewPoint as Default** | Makes this the view that **Restore Default ViewPoint** goes back to, and the view you get when the show is opened. |
| **Restore Default ViewPoint** | Goes back to the default view. |

Viewpoints are part of the layout, so click **Save** after you add or delete one.

{% hint style="info" %}
**iPad:** Use the **View** button in the view controls. It lists your viewpoints and has **Save Current View As…**, **Delete…** and **Restore Default View**.
{% endhint %}
