# Moving Model/Objects

{% hint style="info" %}
**iPad:** Open **Tools > Edit Layout…**. The steps for a touch screen are in the iPad notes on this page.
{% endhint %}

### Moving Objects Around

For a single object, you can left click on the object, (it turns yellow) and with the mouse button still held down, drag it around.

![A line in the preview is clicked, turns yellow and is dragged to another place](../../.gitbook/assets/model.gif)

If models lie on top of each other, click again at the same place to select the next one.

To move more than one object around together:

1. Hold **Ctrl** (**Cmd** on a Mac) and click each model, or drag a box around the models. In 2D, start the box on an empty part, or hold **Shift** to start it anywhere. In 3D, hold **Shift** and drag.
2. Let go of the keys, then drag any of the selected models. They all move together.

{% hint style="info" %}
**iPad:** Tap **Select** (the check mark) at the top right of the preview and tap each model, or touch and hold with two fingers and drag a box around them. The bar that appears works on all of them, for example to align or rotate them. Dragging moves only one model at a time. To drag models together, first [link them into a set](moving-model-objects.md#linking-models-into-sets).
{% endhint %}

In 3D mode a lasso (selection box) is shown while you shift-drag to select props, making it clearer which models will be included in the selection. To add more models, keep **Shift** down and drag another box. If you let go of **Shift** in between, the next box starts a new selection.

While resizing a model in 2D, hold the **Shift** key to retain its aspect ratio so it scales proportionally. Hold **Shift** while you rotate it in 2D to turn it in steps of 5 degrees. Hold **Shift** while you drag the end of a line in 2D, and it jumps to exactly level or upright when it is almost there.

Press **Ctrl+Z** (**Cmd+Z** on a Mac) to undo a move.

{% hint style="info" %}
**iPad:** Choose **Move**, **Rotate** or **Scale** in the bar at the bottom. Turn on **Uniform** to keep the proportions while you scale, and use **Axis** to move along one axis only. **Undo** is at the top left of the preview.
{% endhint %}

### Moving With the Arrow Keys

The arrow keys move the selected models by one unit. Hold a key down to go faster. If you want them to keep the same speed, tick **Disable key acceleration when held down** on the [View page of the Preferences](../chapter-five-menus/file/settings/view.md). In 3D the direction follows the side you are looking from.

{% hint style="info" %}
**iPad:** With a keyboard attached, the arrow keys move the selected model by 1 unit, or by 10 with **Shift**.
{% endhint %}

### Snapping

Right-click an empty part of the preview to turn these on. Both are off at first, and xLights remembers what you choose.

| Option | Description |
| --- | --- |
| **Snap to Models** | A model you drag jumps to the edges and centers of other models when it gets close. Lines show what it is lined up with. |
| **Snap to Grid** | A model you drag jumps to the grid. The spacing is **2D Grid Spacing** in the [background settings](objects.md#2d-background-image). |

{% hint style="info" %}
**iPad:** Turn on **Snap** (to the grid) or **Align** (to other models) in the bar at the bottom while **Move** is chosen.
{% endhint %}

### Locking a Model

Select a model, right-click and choose **Lock** (**Ctrl+L**, or **Cmd+L** on a Mac) so you can't move it by accident. **Unlock** (**Ctrl+U**, or **Cmd+U** on a Mac) frees it again.

{% hint style="info" %}
**iPad:** Tap the lock in the bar that appears near the selected model.
{% endhint %}

## Linking Models into Sets

Models can be linked together into a "set" so that they move as one. Once models are linked, dragging any member of the set moves all of its models together, keeping their relative positions. This is useful for props that should always stay together, such as the elements of a single physical prop made up of several models.

Select two or more models, right-click, choose **Link as Set...** and type a name.

![The right-click menu of two selected models with Link as Set highlighted](<../../.gitbook/assets/layout-link-as-set.png>)

Right-click a model of the set and open **Set** to change it:

| Menu item | Description |
| --- | --- |
| **Add Selected to Set** | Adds the other selected models to the set. Shown when some of the selected models are not in a set yet. |
| **Remove from Set** | Takes the selected models out of the set. |
| **Rename...** | Changes the name of the set. |
| **Manage...** | Opens a list of your models. Tick the ones that belong to the set. You can also change the name here. |
| **Delete** | Unlinks the models. The models themselves stay. |

* To move only one model of a set, hold **Alt** (**Option** on a Mac) while you drag it.
* A model can be in one set only.
* A set that contains a locked model, or a model from the base show folder, does not move.
* Align, distribute and rotate treat a set as one object.

A set is only for moving models. To put one effect on several models, make a [model group](model-groups.md).

{% hint style="info" %}
**iPad:** Select the models and use the **Set** menu in the bar: **Link as Set…**, **Add to Set**, **Remove from Set**, **Rename Set…** and **Delete Set**.
{% endhint %}

## Bulk Edit

With two or more models selected, right-click and open **Bulk Edit** to change a setting on all of them, for example **Tag Color**, **Pixel Size**, **Controller Port** or **Preview**. If all the selected models are of the same type, **Edit Properties...** is there too.

{% hint style="info" %}
**iPad:** With several models selected, a property you change is changed on every selected model that has it.
{% endhint %}

## Bulk Edit Rotate

Selecting multiple models, right clicking and choosing **Bulk Edit > Rotate X**, **Rotate Y** or **Rotate Z** sets the rotation around the chosen axis on all of the selected models at once. Type the angle in degrees (-180 to 180). This is the angle they will have, not an amount that is added to the angle they have now.

![The Bulk Edit menu of several selected models with Rotate X, Rotate Y and Rotate Z](<../../.gitbook/assets/layout-bulk-edit-rotate-menu.png>)

Models whose type does not support rotation around the chosen axis are skipped, and xLights reports which models were skipped. Arches, Candy Canes and Icicles can only be rotated around X. The direction of a line or Poly Line comes from its points, so it can't be rotated here. Locked models are not changed.

{% hint style="info" %}
**iPad:** Select the models and use **Rotate X…**, **Rotate Y…** or **Rotate Z…** in the bar.
{% endhint %}

## Aligning Objects

Select a group of objects, right click and select **Align** (**Top**, **Bottom** etc) to align the selected objects. Which object should they all align to?

The object you selected first, i.e. which will have the blue dots, is the key object that others will align to. To make another selected object the key object, hold **Ctrl** (**Cmd** on a Mac) and click it.

When selecting a group, you can press shift, a box opens and you can drag the mouse around the objects to select the group to align.

| Menu | Choices | Description |
| --- | --- | --- |
| **Align** | **Top**, **Bottom**, **Left**, **Right**, **Horizontal Center**, **Vertical Center**. In 3D also **Front**, **Back**, **With Ground**, **Depth Center** | Lines the objects up with the key object. **With Ground** puts each one on the ground. |
| **Distribute** | **Horizontal**, **Vertical**. In 3D also **Depth** | Spaces three or more objects evenly between the two outermost ones. |
| **Resize** | **Match Width**, **Match Height**, **Match Size**. In 3D also **Match Depth** | Gives the objects the size of the key object. |

For one model, the right-click menu has **Flip Horizontal** and **Flip Vertical**, and in 3D **Align With Ground**.

{% hint style="info" %}
If the result is not what you wanted, press **Ctrl+Z** (**Cmd+Z** on a Mac) to undo it.
{% endhint %}

{% hint style="info" %}
**iPad:** With several models selected, the bar has **Align**, **Distribute**, **Match Size** and **Flip**. The key object is called the **Leader**.
{% endhint %}
