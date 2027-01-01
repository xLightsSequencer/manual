# Models

## Models

Each model and model group in the sequencer has a row, with its name to the left of the grid. Right click the name for a menu of everything you can do with the row. The **Model** submenu works on the whole model and the **Row** submenu works on one row (layer) of it.

![Right click menu of a model row with the Model submenu open](<../../.gitbook/assets/sequencer-model-menu.png>)

{% hint style="info" %}
**iPad:** Touch and hold the model name to open the menu. It has most of the same tools, but without the Model and Row submenus.
{% endhint %}

### Row Menu

| Menu item | What it does |
| --- | --- |
| **Insert Layer Above**, **Insert Layer Below**, **Insert Multiple Layers Below** | Adds [layers](layers/README.md) to the model. |
| **Delete Layer**, **Delete Multiple Layers**, **Delete Unused Layers** | Removes layers. Unused layers are the ones without effects. |
| **Edit Layer Name** | Gives the layer a name of its own. |
| **Show All Timing Tracks** | Brings back the timing tracks that are hidden. You only see it when there are any. |
| **Hide Unused Submodels**, **Show All Submodels** | Shows only the submodels that have effects, or all of them. |
| **Show All Effects** | Opens the rows that have effects on them. |
| **Collapse All Models**, **Collapse All Layers** | Closes all open rows. |
| **Convert To Effect** | Turns channel data that you imported as a data layer into effects. |
| **Promote Node Effects** | Moves effects on single nodes up to the strand or model when they are the same on all of them. |
| **Edit Display Elements** | Opens the window where you choose the rows of the [view](views.md). |

These items are in the **Model** submenu:

| Menu item | What it does |
| --- | --- |
| **Disable Render**, **Enable Render**, **Enable Render On All Models** | Leaves the model out of rendering, or puts it back. |
| **Play** | Plays the model in the Model Preview window. See [Play](models.md#play). |
| **Export**, **Render and Export**, **Export Selected Model Effects**, **Render and Export Selected Model Effects** | Saves the effects of the model to a file. See [Export Model](models.md#export-model-render-and-export). |
| **Select Effects**, **Select Effects incl SubModels**, **Cut Effects**, **Copy Effects**, **Copy Effects incl SubModels**, **Paste Effects** | Works on all effects of the model at once. |
| **Copy Layers/SubModels to Models** | Copies the layers, with the submodels if you want, to other models. |
| **Delete Effects**, **Delete SubModel Effects**, **Delete Strand Effects**, **Delete Node Effects** | Deletes the effects of the model, or only those at one level. |
| **Convert Effects to 'Per Model'** | Model groups only. Changes the effects so that each model in the group shows the whole effect. |

The **Row** submenu has the select, cut, copy, paste and delete items for one row, and **Create Timing From Effects**, which makes a timing track with a mark for each effect on the row. For a model group it also has **Convert Effects to 'Per Model'**.

### Play

If the Model Preview window is open, you can play the model effects in the window by right clicking the model name and selecting **Model > Play** (**Play Model** on the iPad). The sequencer will start playing and the Model Preview window will show the selected model.

You can also double click an effect in the grid to play only that effect. This is the default for double clicks and can be changed in [**File > Preferences > Effects Grid**](../chapter-five-menus/file/settings/effects-grid.md).

### Export Model / Render and Export

This function is used if you wish to export effects from your model to another sequencer, such as LOR, LSP, Vixen, HLS. It can also be used to export an eseq (effect sequence) to the Raspberry Pi Falcon Player (FPP). Effect files are .fseq format files with an .eseq extension. These special sequence files contain only the channels for a specific effect and always start at channel 1 in the sequence file. The actual starting channel offset for the Effect is specified when you run it on the FPP.

{% hint style="success" %}
Eseq (effect sequences) can be played on the FPP any time while a main fseq sequence is running and you can have as many effect sequences running as you want on different elements of your display. If you create an eseq called ‘background.eseq’ and upload to the FPP, it will execute as soon as the FPP has started i.e. no definition is required on the FPP.
{% endhint %}

Right click the model name and select **Model > Export** or **Model > Render and Export**.

‘Render and Export’ renders the model to a clean buffer and thus would ONLY contain the data from the effects on that model.

‘Export’ could include data from other sources that may affect the model such as data layers, model groups, overlapping models.

To export only the effects you have selected, use **Export Selected Model Effects** or **Render and Export Selected Model Effects**.

You will then be presented with a window where you select the **File format**. The title of the window is **Export Model** or **Render and Export Model**, depending on what you chose. Click **Export...**, choose the folder and the file name, and save.

![Export Model window with the list of file formats](<../../.gitbook/assets/sequencer-export-model.png>)

| File format | Use |
| --- | --- |
| **xLights and FPP sequence (.fseq)** | Sequence file with only the channels of this model. The only format for a model group. |
| **FPP sub-sequence (.eseq)**, **FPP sub-sequence, compressed (.eseq)** | Effect sequence for FPP. |
| **LOR clipboard (.lcb)**, **LOR S5 clipboard (.lcb)** | Light-O-Rama. |
| **Vixen routine (.vir)** | Vixen. |
| **Hinkle Lighting Sequencer (.hlsnc)** | HLS. |
| **Light Show Pro** | LSP. |
| **Minleon Network Effects Controller (.bin)** | Minleon controllers. |
| **GIF image (.gif)** and the video formats | See [Model Export as Video](models.md#model-export-as-video). |

Status messages will be displayed on the last line of the xLights window as the model is exported. The save window starts in your show folder, or in your FSEQ folder for .fseq and .eseq files.

{% hint style="info" %}
**iPad:** Touch and hold the model name and choose **Export Model as FSEQ** or **Export Model as Sub Sequence** (**Export Group as FSEQ** for a model group). You can export the whole sequence, the loop range or the selected effects. The formats for other sequencers are not on the iPad.
{% endhint %}

{% hint style="success" %}
You can use this functionality to export a model’s effects to the Falcon Player and then use the effect to run a continuous background sequence such as a “Tune to” sign, independently of sequences running in the fseq file.
{% endhint %}

### Model Export as Video

You can export your effects as a video file. It generates a low res video which can be used in the video effect or in other sequencers. The video formats are not offered for model groups, or for models that are drawn point to point, such as single lines, arches and poly lines. Right click the model name, select **Model > Export** and then select one of the video formats. Click **Export...**, choose the folder and the file name, and save.

![Export Model window with a video format selected](<../../.gitbook/assets/sequencer-export-model-video.png>)

| File format | Use |
| --- | --- |
| **Video, compressed (.mp4)** | Small file. |
| **Video, high quality (.mp4)** | Larger file with a better picture. |
| **Video, HD ProRes (.mov)**, **Video, ProRes 4444 (.mov)** | For video editing programs. |
| **Video, lossless RGB (.mov)** | Exact colors. The best choice if you use the video in xLights again. |
| **Video, uncompressed (.avi)** | Exact colors, but .avi files may not open on a Mac. For a Mac, use the lossless RGB format instead. |
| **GIF image (.gif)** | Animated picture. |

{% tabs %}
{% tab title="Windows" %}
All formats are in the list.
{% endtab %}

{% tab title="Mac" %}
All formats are in the list, except the uncompressed .avi.
{% endtab %}

{% tab title="iPad" %}
Touch and hold the model name and choose **Export Model as Video** or **Export Model as GIF**. The video formats are **Compressed (.mp4)**, **High Quality (.mp4)**, **ProRes 4444 (.mov)**, **HD ProRes 1080p (.mov)** and **Lossless RGB (.mov)**.
{% endtab %}

{% tab title="Linux" %}
All formats are in the list.
{% endtab %}
{% endtabs %}

### Toggle Strands and Nodes

From the sequencer grid view, right click on a model name, and click on the **Toggle Strands (Shift+DblClick)** option, to display all strands for the model.

![A matrix row opened to show its strand and the nodes of the strand](<../../.gitbook/assets/sequencer-strands-and-nodes.png>)

{% hint style="success" %}
Double click a model name to show or hide its submodels. Hold **Shift** while you double click to show or hide its strands as well. Double click a strand to show its nodes. When expanding a model you can use the right-click menu to hide any unused submodels so only the ones with effects are shown.
{% endhint %}

With the strands view open (i.e. displayed), right click on a strand to either toggle the strands closed or to select **Toggle Nodes** and display the nodes for a strand.

{% hint style="info" %}
**iPad:** Tap the arrow beside the model name, or double tap the name, to show or hide its strands and submodels. Do the same on a strand for its nodes.
{% endhint %}

This is often useful to see how a particular effect has been rendered down to the node level.

{% hint style="success" %}
Dropping an effect on a Model group will give different results than dropping the same effect on every model of the group (because in the former case the canvas is treated as a whole matrix and then the effect is applied to the models within it). Some effects work at the Group level better than others.
{% endhint %}

{% hint style="success" %}
If a model has [submodels](../chapter-four-tabs/sub-models.md) they will be listed above the strand names. You then can use these to define an effect applied only to the submodel.
{% endhint %}

On the left column of the sequencer tab, Model Groups have a symbol after the name that distinguishes them from Models.

![Row names with the symbol after the model groups marked](<../../.gitbook/assets/sequencer-group-icon.png>)

![A model group opened to show the models in it](<../../.gitbook/assets/sequencer-group-expanded.png>)

{% hint style="success" %}
When on the sequencer tab, if you right click on a Model group, the menu will display a **Toggle Models** option which will display all the models under the Model group (or hide them if you select the option again). You can also double click on the Model Group to obtain the same results. On the iPad a model group has a folder symbol in front of its name.
{% endhint %}
