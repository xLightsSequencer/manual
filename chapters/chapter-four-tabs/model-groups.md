# Model Groups

## Model Groups

A Model Group defines a collection of models. It is an optional entity, but very useful, in that many effects can be sequenced against the Model Group and xLights will then generate effects on all the models in the group.

A model can belong to more than one Model Group. As an example, a model ‘Arch1’ can belong to the ‘All Models’ group as well as the ‘Arches’ group. A group can also contain submodels and other groups.

You can also have models that do not belong to a Model Group - for example a matrix that you wish to sequence effects on separately, such that dropping an effect on the ‘All Models’ group does not affect the matrix.

Groups are on the **Groups** page to the left of the layout preview.

{% hint style="info" %}
**iPad:** Open **Tools > Edit Layout…** and choose the **Groups** tab in the sidebar. The iPad steps are given with each task below.
{% endhint %}

### Add Group

To create a Model Group, right-click in the list of groups and choose **Add Empty Group**. Enter a name in the window that opens and click **OK**.

![Right-click menu of the group list with Add Empty Group](<../../.gitbook/assets/layout-group-add-empty-menu.png>)

In the layout preview, a Model Group can be added by selecting multiple models, right-clicking, and selecting **Create Group** (**Ctrl+G**, or **Cmd+G** on a Mac).

![Right-click menu of the layout preview with Create Group, eight arches selected](<../../.gitbook/assets/layout-group-create-menu.png>)

**Add to Existing Groups** in the same menu adds the selected models to groups you already have, and **Remove from Existing Groups** takes a model out of the groups you tick.

{% hint style="info" %}
**iPad:** Tap **+** at the top of the **Groups** list. Or tap the tick button at the right edge of the preview, tap the models that belong together, then tap **Group > Create New Group…** in the bar that appears. **Group > Add to Group…** adds them to a group you already have.
{% endhint %}

In xLights, Model Groups are sequenced against an internal grid representation.

The **Default Layout Mode** and **Max Grid Size**, under **More Settings**, set how this internal grid is calculated when effects run across a model group.

![Default Layout Mode list of a group](<../../.gitbook/assets/layout-group-default-layout-mode.png>)

If **Grid as per preview** is selected, then the buffer is laid out exactly as the house preview appears, so the empty space around the models counts too.

If **Minimal Grid** is selected, then the buffer is only the area just surrounding the models of the group. New groups use this mode.

The stack, per model, single line, overlay and pixel modes arrange the models in the same way as the render styles with those names. See [Layer Settings](../chapter-four-sequencer/layers/layer-settings.md).

The **Per Model Default** layout option can also be chosen for a model group. When selected, any effect placed on the group that uses the _Default_ render style is automatically rendered per-model on that group, rather than across a single combined buffer.

**Max Grid Size** (10 to 4000, default 400) limits the width and height of the two grid modes. A larger grid is scaled down to it.

{% hint style="success" %}
Select minimal grid wherever you can. Large grid sizes can significantly slow down rendering, particularly on some effects like fan and shockwave.
{% endhint %}

### Modify Group

To modify the models that form part of a group, click on the group name.

The models that are currently in the group will be displayed in the **Models in Group** list on the right and the other models will be displayed in the **Add to Group** list on the left. Use the arrows to add or remove models as required, double-click a model, or drag it. Click **Save** below the preview when done.

{% hint style="info" %}
The order of the models in the **Models in Group** list determines the render order of the Group Render Styles. 'Per Model' group render styles are rendered in model order top to bottom. Use the up and down arrows, or drag a model, to change it.
{% endhint %}

![Settings of a model group with More Settings open](<../../.gitbook/assets/layout-group-panel.png>)

| Option                              | Description                                                                                                                  |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Name**                            | The name of the group. Type a new one to rename it.                                                                          |
| **Tag Color**                       | A color to recognize the group by in the list and in the sequencer.                                                          |
| **Aliases**                         | Other names for this group. They are used to match it when a sequence calls it something else.                               |
| **Default Layout Mode**             | How the internal grid is made. See above.                                                                                    |
| **Default Camera**                  | The camera new effects on this group start with when they use a **Per Preview** render style: **2D** or one of your saved 3D viewpoints.                    |
| **Max Grid Size**                   | The largest width and height of the grid (10 to 4000, default 400).                                                          |
| **Preview**                         | The preview that shows the group: **Default**, **All Previews**, **Unassigned** or one of your own.                          |
| **Center Offset**                   | For **Minimal Grid** only: moves the center across or up, in thousandths of the width or height, by adding empty space on one side. Use it for effects that should center on one of the models (X and Y, -5000 to 5000, default 0). |
| **Show SubModels to Add**           | Also lists submodels in **Add to Group** (on by default).                                                                    |
| **Show Inactive Models to Add**     | Also lists models that are not **Active** (off by default).                                                                  |
| **Show Model Groups to Add**        | Also lists other groups (on by default).                                                                                     |
| **Show Only Models In Current View**| Lists only the models of the preview you have open (on by default).                                                          |
| **Filter**                          | Shortens the **Add to Group** list to names with this text.                                                                  |

To put the center in the preview, select only the group in the 2D view, right-click where the center should be and choose **Set Center Offset Here**.

Right-click the **Models in Group** list for these choices:

* **Copy From...** adds the models of another group that are not in this group yet.
* **Sort By Name** lists the models alphabetically.
* **Sort By Location** orders them from left to right in the layout.
* **Clear** removes all models from the group.

Because the order of the models determines the render order for _Per Model_ group render styles, sorting is a quick way to set a sensible default order.

{% hint style="info" %}
**iPad:** Tap a group to see its settings. **Layout group** is the preview that shows it. Under **Members**, tap **+** to add models, the red minus to remove one, and drag a member by its handle to change the order. **Layout style** is the default layout mode and **Grid size** the maximum grid size. Sorting and **Copy From...** are only on the desktop.
{% endhint %}

### Delete Group

To remove a Model Group, right-click it in the list and select **Delete Group**, then confirm. This will not change or remove any of the underlying models. However, any effects that have been placed on the group itself in the open sequence are removed. xLights asks first if there are any.

![Right-click menu of a group with Delete Group](<../../.gitbook/assets/layout-group-delete-menu.png>)

{% hint style="info" %}
**iPad:** Swipe the group to the left and tap **Delete**.
{% endhint %}

### Rename Group

To rename a Model Group, right-click it in the list and select **Rename Group**, or type a new **Name** in the group settings. On the iPad, tap the pencil beside **Name**.

![Right-click menu of a group with Rename Group](<../../.gitbook/assets/layout-group-rename-menu.png>)

{% hint style="info" %}
Selecting a Model Group in the list highlights its models in the preview. The other models stay visible.
{% endhint %}

### Clone Group

Create a copy or clone of the currently selected group, with the same models.

![Clone Group in the right-click menu](<../../.gitbook/assets/layout-group-clone-menu.png>)

### Delete Empty Groups

Delete any model group that is empty and contains no models or groups.

![Delete Empty Groups in the right-click menu](<../../.gitbook/assets/layout-group-delete-empty-menu.png>)

### Change Several Groups at Once

Select two or more groups and right-click to set the same color or preview on all of them with **Bulk Edit Tag Color** and **Bulk Edit Preview**.

{% hint style="success" %}
It is useful to have a Model Group (say “All Models”) and include all the models for your show and include that model group on the layout tab.
{% endhint %}
