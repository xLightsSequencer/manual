# Download/Import Models

## Download/Import Models

The last buttons in the row of model buttons above the Layout preview bring in models that somebody else made: **Download** gets models from vendors over the internet, and **Import Custom** opens a model file from your computer.

![Download and Import Custom at the end of the row of model buttons](<../../.gitbook/assets/layout-download-import-buttons.png>)

{% hint style="info" %}
**iPad:** Open **Tools > Edit Layout…**. The import, import from show and download buttons are in the column at the right edge of the preview. The steps are below.
{% endhint %}

## Import Model

![Import Custom button beside the preview list](<../../.gitbook/assets/layout-import-custom-button.png>)

After selecting the **Import Custom** button, click on the layout preview, drag out a box and release, to set the place and size of the imported model.

![Empty Model Box](<../../.gitbook/assets/image (207).png>)

Then select the file in the file window.

![File Select Window](<../../.gitbook/assets/image (781).png>)

![Imported Model ](<../../.gitbook/assets/image (1138).png>)

{% hint style="info" %}
**iPad:** Tap the outlined button with the arrow into two squares, below **+**, and choose the file. Then tap the preview where the model should go. If the file holds several models, you first choose the preview for them. For a DMX fixture file with several modes, choose one in **Select DMX Mode** and tap **Place**.
{% endhint %}

These files can be imported:

| File                 | What it is                                                                                |
| -------------------- | ----------------------------------------------------------------------------------------- |
| **.xmodel**          | An xLights model, exported from another layout or supplied by a vendor                     |
| **.lff**, **.lpf**   | A Light-O-Rama prop file                                                                  |
| **.gdtf**            | A DMX fixture definition, for example of a moving head                                    |

The imported model will be the same model type it was exported as. If the .xmodel file contains a custom model, the imported model will also be a custom model.

A single .xmodel file can contain more than one model, allowing several models to be exported and imported together. When a multi-model file is imported, the models keep their relative positions to one another rather than being stacked on top of each other.

If the file also holds model groups, xLights lists them and you tick the ones to import. **Cancel** in that list imports the model without its groups.

An imported model has no controller yet. Set its **Controller**, **Port** and **Model Chain** in the [model settings](models/model-attribute/README.md).

{% hint style="info" %}
If a vendor offers a certified version of the model you import, xLights asks **Use Vendor Certified Model?** On Windows, tick **Ignore vendor model recommendations** on the **Other** page of the preferences to stop this question.
{% endhint %}

## Import Models from Another Show

To bring in many models at once, right-click an empty part of the layout preview and choose **Import Previews/Models/Groups/Viewpoints**.

1. Choose the `xlights_rgbeffects.xml` file in the other show folder.
2. Tick what you want. **Filter** narrows the list, **Select All** and **Select None** tick or clear it, and **More...** has further choices, such as only the models or only the groups.
3. Click **Import**.

The models are added to the preview you have open. To keep them in a preview with the same name as in the other show, tick that preview as well.

* A model whose name is already in use gets a new name.
* A group whose name is already in use is not made twice. The imported models are added to the group you have.
* If both layouts have a ruler, the imported models are scaled to match your ruler, so they arrive at a realistic size.

**Import LOR S5 Models/Groups** in the same menu does this with the previews of Light-O-Rama S5 (`LORPreviews.xml` or a `.lorprev` file).

{% hint style="info" %}
**iPad:** Tap the filled button with the arrow into two squares, below the import button. **Import From Show** opens: tap **Choose File…**, pick the other show's `xlights_rgbeffects.xml`, tick the items and tap **Import**. Light-O-Rama previews can't be imported on the iPad.
{% endhint %}

## Download Model

![Download button in the row of model buttons](<../../.gitbook/assets/layout-download-button.png>)

After selecting the **Download** button, click and drag out a box and release on the layout preview to set the place and size of the downloaded model.

![Empty Model Box](<../../.gitbook/assets/image (207).png>)

The **Download Models** window will appear where you can select the desired model you would like to insert. It needs an internet connection.

![Download Models window with a snowflake selected](<../../.gitbook/assets/layout-download-models-dialog.png>)

* Type in the search box to find a model by name, or open a vendor in the list.
* Click a vendor to see its details and a link to its website. **Don't download this vendor's list of models** leaves a vendor out, which makes the window open faster.
* Click a model to see its pictures, size and notes. **<** and **>** step through the pictures.
* Some models come in more than one wiring. Choose the wiring in the list, below the model.
* Models shown in orange cannot be downloaded.

The window supports multi-select, so you can choose several models and download them all at once. Hold **Ctrl** (**Cmd** on a Mac) or **Shift** while you click.

Click **Insert Model** (**Insert 3 Models** when three are selected) and the model will be added to your layout.

![ChromaFlake Model](<../../.gitbook/assets/image (487).png>)

{% hint style="info" %}
**iPad:** Tap the cloud button with the down arrow. In **Download Model**, open a vendor, then a model, and tap a wiring to download it. Then tap the preview where the model should go. One model is downloaded at a time.
{% endhint %}

{% hint style="info" %}
Models for supported built in model types like trees, stars and wreaths (circle model) are usually not in the list. Use the model buttons for those.
{% endhint %}

{% hint style="info" %}
If a model is incorrect or missing please contact the specific vendor.
{% endhint %}

{% hint style="info" %}
The list of models is supplied by vendors that support the xLights project. Encourage your specific vendor to support the project if they want their models to be included.
{% endhint %}
