# Views

## Views

A view is a list of models and the order in which they are displayed on the sequencer. Choose one from the **View** list above the model names.

![View list open with Master View and two other views](<../../.gitbook/assets/sequencer-view-drop-down.png>)

Views are saved with the show, not with one sequence. Once you have set up a view with the models that you require, it is available in any sequence that you open.

{% hint style="success" %}
If you put Model Groups in a view, the sequencer shows a list of the groups. Double-click a group to open the list of models within the group.
{% endhint %}

Multiple views can be defined, with each view defining a list of models that are to be displayed and the sequence that they should be displayed in. For example:

* A 'Static Model' view may contain all elements that are non RGB.
* An 'Import Model' view may contain only elements that you wish to sequence after importing other data from other sequencers.
* A 'Halloween Model' view may contain only elements that you wish to sequence for Halloween.

### The Master View

The Master View is a special view that xLights makes for you. It contains all the models of the open sequence, so each sequence has its own. It also determines the [rendering order](render-all.md#rendering-order). Any model that you add to another view while a sequence is open is added to the Master View of that sequence as well.

### Opening Display Elements

You make and change views in the **Display Elements** window. Open a sequence first.

{% tabs %}
{% tab title="Windows" %}
Choose **View > Windows > Display Elements**, press **Ctrl+F7**, or right-click a model name in the sequencer and choose **Edit Display Elements**.
{% endtab %}

{% tab title="Mac" %}
Choose **View > Windows > Display Elements**, press **Cmd+F7**, or right-click a model name in the sequencer and choose **Edit Display Elements**. The arrow buttons in the window look different from the ones in the pictures below, but are in the same places.
{% endtab %}

{% tab title="iPad" %}
Choose **Edit Display Elements…** in the View menu, or press **Shift+Cmd+D**. See [Views on the iPad](#views-on-the-ipad) for the differences.
{% endtab %}

{% tab title="Linux" %}
The same as on Windows.
{% endtab %}
{% endtabs %}

![Display Elements window with Master View selected](<../../.gitbook/assets/sequencer-display-elements.png>)

The window has three lists: **Available**, with the models that are not in the view, **View**, with your views, and **Added**, with the models in the selected view. Type in **Filter models...** or **Find model...** to find a model in a long list. The arrows beside **Find model...** go to the previous or the next match.

### Creating and deleting views

To create a new view, click **Add**, enter a unique name and click **OK**. You can use letters, numbers, spaces, underscores and hyphens.

![Create View window over Display Elements, with the Add button marked](<../../.gitbook/assets/sequencer-create-view.png>)

To delete a view, select it in the **View** list, click **Delete** and confirm.

![View selected in the list, with the Delete button marked](<../../.gitbook/assets/sequencer-delete-view.png>)

The other buttons beside the list:

| Button | What it does |
| --- | --- |
| **Rename** | Gives the view another name. You can also double-click the view. |
| **Clone** | Makes a copy of the view. This also works for the Master View. |
| **Import...** | **View From Layout File** copies views from the `xlights_rgbeffects.xml` file of another show. **Master View From Sequence File** makes a view from the Master View of another sequence. |
| **Copy To Master** | Gives the Master View of the open sequence the models and the order of this view. Models that are not in this view are removed, unless they have effects. |
| **^** and **v** | Moves the view up or down in the list |

The Master View can't be deleted, renamed or moved.

{% hint style="warning" %}
**Copy To Master** changes the order in which your models render. See [Rendering order](render-all.md#rendering-order).
{% endhint %}

### Adding and removing models

To add models, first select the view, then select the models under **Available** on the left, and then click the right arrow button.

![Three steps to add a model: select the view, select the model, click the right arrow](<../../.gitbook/assets/sequencer-view-add-model.png>)

To remove models, select them under **Added** and click the left arrow button.

![Three steps to remove a model: select the view, select the model, click the left arrow](<../../.gitbook/assets/sequencer-view-remove-model.png>)

The double left and right arrows add or remove all the models.

![Buttons to add all and remove all models](<../../.gitbook/assets/sequencer-view-add-remove-all.png>)

You can also double-click a model to move it to the other list, or drag it there.

Removing a model from an ordinary view only takes it off the list. Its effects stay.

{% hint style="warning" %}
Removing a model from the **Master View** also deletes the effects that you have created for it in the open sequence. If the model has effects, you are asked to confirm this first. Removing a timing track from the **Master View** deletes the timing track. You are asked to confirm that as well.
{% endhint %}

### Changing the order

To change the position of a model within the view, select it and click one of the arrows: **^** and **v** move it one place, **^^** and **vv** move it to the top or the bottom. You can also drag the model, here or in the sequencer.

![Model selected in the Added list, with the four move buttons marked](<../../.gitbook/assets/sequencer-view-move-buttons.png>)

To sort the whole list, right-click it and choose **Sort**. You can sort by name, by controller and port, by start channel or by type, with the groups at the top if you like, or in the same order as the Master View.

### Showing and hiding models

Within each view, the models that are part of the view can be marked as visible or not visible via the ![Eye button](../../.gitbook/assets/eye-16.PNG) button to the left of the model.

{% hint style="info" %}
This is saved in the sequence. A model that you hide is hidden in all views of the open sequence, but not in your other sequences.
{% endhint %}

Right-click the **Added** list to do this for many models at once: **Hide All**, **Hide Unused** and **Show All**. **Remove Unused** takes the models without effects out of the view, and **Select Unused** and **Select Used** only select them.

### Timing tracks

A timing track that you add to a view is added to that view only. To have the visible timing tracks in every view, right-click a timing track name in the sequencer and choose **Add Timing Tracks to All Views**. On the iPad, this item is in the View menu above the row names.

### Views on the iPad

* Your views are in the sidebar. Use the buttons there to add, delete, rename, clone or move a view, or touch and hold a view.
* **Add All** and **Remove All** take the place of the double arrows. The Master View has no **Remove All**. Drag the models to change their order.
* The eye buttons, the sort menu and **Bulk Actions** (**Show All**, **Hide All**, **Hide Unused**, **Remove Unused**) are there when the Master View is selected.
* **Copy To Master** works as on the desktop.
* **Import View…** makes a view from the Master View of another sequence. It can't read views from a layout file.
