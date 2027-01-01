# Import

## Import

![Import menu with Import Effects and Open Original File](<../../.gitbook/assets/menu-import.png>)

### Import Effects

Import Effects copies effects from another sequence into the sequence that is open. This option should be used when importing purchased sequences from different vendors. A sequence must be open.

xLights can import from several sequence programs. Choose the kind of file in the type list of the file window, or leave it on **All**. HLS files do not show under **All**, so choose the HLS type for those. xLights remembers the type and the folder for the next time.

| Program | File types | On the iPad |
| --- | --- | --- |
| xLights sequence | .xsq, or .xml for old versions | Yes |
| xLights sequence package | .zip, .piz, .xsqz | Yes |
| SuperStar | .sup | Yes |
| Light-O-Rama | .lms, .las, .loredit (S5), .lpe (Pixel Editor) | Yes |
| HLS | .hlsIdata | Yes |
| Vixen 2 | .vix | Yes |
| Vixen 3 (limited) | .tim | Yes |
| LSP 2 | .msq | No |
| VSA | .vsa | No |

An import is one step in Undo. If you do not like the result, use **Edit > Undo**.

### Open Original File

After an import, xLights remembers which sequence the effects came from. **Import > Open Original File** lists those sequences. Pick one to open the import window with that sequence again, for example to import one more model. If the file has been moved or deleted, xLights tells you so.

The menu item is gray when the open sequence has no remembered source.

### Importing an xLights Sequence

The following example describes how to use this function to import effects from an xLights sequence.

* First ensure that you have created or opened a sequence that has the models you want to import to. The import window lists the models and groups in the **Master View** of the sequence. If there are none, there is nothing to import to. See [Views](../chapter-four-sequencer/views.md).

This process can be used to

* Import effects from an xLights sequence from another user
* Import effects from another of your (e.g. older) xLights sequences into an existing xLights sequence

#### Step 1

This step is optional. xLights can import straight from a zip file or a package, without unzipping it. But if you look at the donor sequence first, it is easier to decide what goes where.

Create a new directory and unzip the sequence files to that directory. It is recommended to create this directory within your show folder. The zip file should contain the xlights\_rgbeffects.xml, the sequence.xsq (or sequence.xml) and any other required files (images, shaders, etc.). Change the show folder in xLights to the new directory with **File > Select Show Folder**. Copy the music file to the new folder if it is missing.

![Window for selecting the show directory](<../../.gitbook/assets/image (426).png>)

Open the sequence, click on **Render All** and save the sequence. You should be able to see how the lights flow in the House Preview window. Study the sequence and determine which models you wish to copy to your own models.

![Sequencer tab with a donor sequence open, with the Save and Render All buttons marked on the toolbar](<../../.gitbook/assets/import-donor-main-window.png>)

{% hint style="success" %}
Write down the model names from the shared sequence, as you will need to know those when you import.
{% endhint %}

Look for the correct quantity of elements in the donor sequence that will match your elements. For example, if you have 4 windows but the donor sequence has 8, pick the 4 windows that you want to copy.

Make a note of the names of each donor model you want to copy to a model of your own layout. Watch the sequence several times.

#### Step 2

Make sure you have the appropriate music file in your own show or media folder. Close the sequence you were watching, and change the show folder back to your own with **File > Select Show Folder**.

If importing into a new sequence, then

* Create a new musical sequence, select timings and add your display elements or select a view.
* Save the sequence.

Else

* Open the sequence you want to import into, add your display elements or select a view.

{% hint style="success" %}
Ensure that your models are in your sequence before you start the import, else you won't have any models to import into.
{% endhint %}

Select **Import > Import Effects**.

![Import menu with Import Effects and Open Original File](<../../.gitbook/assets/menu-import.png>)

Select the donor sequence (.xsq or .xml) or the zip file.

The **Import Effects** window opens. At the top left are the options and a list of the timing tracks to import. Below them are the models and model groups from YOUR sequence (**Model**). Blue items are model groups. On the right (**Available**) are the models, groups and submodels that have effects in the donor sequence.

There are several ways to map a model:

* Drag a name from the **Available** list to the **Map To** column, in the row of the model you want to import to.
* Click your model's row, and then double-click a name in the **Available** list.
* Click a name in the **Available** list, and then double-click the **Map To** cell, if that cell is still empty.

To remove a mapping, double-click its row in the list of your models.

![Import Effects window before anything is mapped](<../../.gitbook/assets/import-effects-window.png>)

Names in the **Available** list turn gray when used. They can still be used again, even when grayed out. If you drag or double-click a second name for a row that already has one, xLights asks whether to **Replace** it or **Add Additional**.

![Import Effects window with several models mapped, and the used names in gray](<../../.gitbook/assets/import-effects-mapped.png>)

When done, click **Save Map...** and save the map file. You can load this file later, when you import another sequence made for the same donor layout.

![Save mapping window with a name for the .xmap file](<../../.gitbook/assets/image (337).png>)

Click **Import** when done.

### Mapping Dialog Options

The Import Effects window provides a number of options to make mapping larger or repeated imports faster.

#### Options at the top left

Some options are only there for some kinds of files. xLights remembers **Lock effects on import**, **Convert render style** and **Store matrix face definitions in the sequence** for the next import.

| Option | What it does | Default |
| --- | --- | --- |
| **Time adjustment (ms)** | Moves all imported effects later, or earlier with a negative number. Not there for xLights sequences. | 0 |
| **Map strands and CCR ribbons** | Lists the strands and CCR ribbons of the donor sequence in place of its models, so you can map them one by one. Not there for xLights sequences. | Off |
| **Erase existing effects on imported models** | Clears the effects on the models you map, before the import. | Off |
| **Lock effects on import** | Locks the imported effects so you do not change them by accident. | Off |
| **Convert render style** | When you map a model to a group, changes the render style to Per Model where possible, so the effect runs on each model in the group. | Off |
| **Remember the source sequence** | Adds the source to **Import > Open Original File**. | On |
| **Import model blending** | Takes over the model blending setting of the donor sequence. Only for xLights sequences. | On |
| **Store matrix face definitions in the sequence** | Keeps faces made of pictures in this sequence, and does not add them to the models in your layout. A prop that has its own faces with lights, such as a singing bulb, keeps using its own face. Only for xLights sequences. | On |
| **Import media** | Copies pictures, videos and shaders from the package that the mapped effects use. **Media Options...** sets the folder for each kind. | On |
| **Timing Tracks** | Tick the timing tracks you want. Tracks that you already have are not ticked. Right-click for **Select All** and **Select None**. | |

#### The list of your models

* **Filter models** – Type part of a name to show only the models that match. **Hide unmapped** shows only the rows that have a mapping, and **Collapse All** closes all submodels. Hidden rows are still imported.
* **# Effects** – On the left, this is the number of effects your model already has. On the right, it is the number of effects in the donor sequence, which helps you decide which elements are worth mapping.
* **Clear All / Clear Selected** – Right-click the list to clear every mapping at once, or only those of the selected rows, without having to start over.
* **Add Empty Group** – Right-click the list to add an empty group to your layout, and map effects to it.
* **Sorting** – Right-click the list to sort by name or in the order of the Master View. Submodels can be sorted within their model.
* **Edit Display Elements...** – Right-click the list to add models to the sequence without leaving the window.

#### The list of available models

* **Filter sources** – Shows only the names that match.
* **Show timeline** – Shows a small timeline for each name, so you can see when its effects play. xLights remembers this setting.
* **Show compare** – Shows the donor's model next to yours, so you can see whether they look alike. Only for xLights sequences.
* **Add Group to Layout and Map** – Right-click a group of the donor to add the same group to your layout and map it.

#### Buttons

| Button | What it does |
| --- | --- |
| **Auto Map** | Maps all names that are the same on both sides, or that match an [alias](../chapter-four-tabs/models/README.md#aliases) of your model. |
| **AI Map** | Asks the AI service for a mapping. It is only there when an AI service is set up. |
| **Load Map...** | Loads a map file. If you already have mappings, xLights asks: **Clear & Replace** starts over, **Merge** adds the file to what you have. So you can load several map files after each other. |
| **Save Map...** | Saves the mapping in a file. |
| **Update Aliases** | Adds the donor names as aliases of the models you mapped them to. The next time, **Auto Map** finds them by itself. |
| **Import** | Imports the effects. |

A warning button appears when some mappings of a map file could not be used. Click it to see which ones.

{% hint style="success" %}
Do you import often? Give Import Effects a key of its own in [**File > Key bindings**](file/README.md#key-bindings).
{% endhint %}

### Moving Heads

Some sequences move their moving heads with DMX effects, which only fit the heads they were made for. If your layout has moving heads too, xLights asks **Convert the DMX moves to Moving Head effects?** when you choose such a sequence to import. Click **Convert...**. If you click **Skip**, you can still do it later with the **Moving Heads...** button. Your heads then aim the same way as in the donor sequence.

![Convert Moving Heads window with the pattern, the donor head that each of four heads copies, and the options](<../../.gitbook/assets/import-convert-moving-heads.png>)

1. In the **Convert Moving Heads** window, pick a **Pattern**. It matches all your heads to the heads of the donor sequence at once. If you aren't sure, keep the one that is already chosen.
2. Check the list. **Your head** is a head in your layout, and **Copies** is the donor head that it follows. Choose **(none)** to leave a head out.
3. Set the options:
   * **Put all moves on one row** uses your group of these heads, so that the whole move is one effect.
   * **Get heads in place while they are dark** moves a head to the start of its next move while its light is off.
   * **Show a report after the import** tells you what was converted, changed and left out.
4. Click **OK**, and then finish the import as usual. Nothing changes in your sequence until you click **Import**.

You don't have to map the moving heads yourself. If the layout of the donor sequence is missing, xLights doesn't ask at first. Click **Moving Heads...** and choose the xlights\_rgbeffects.xml file of that sequence. If xLights says that the sequence is not compatible with your head setup, correct the settings of that head on the **Layout** tab, or choose **(none)** for it.

### AI and Lua Auto-Mapping

When an AI service is set up on the [Services](file/settings/services.md) page of the preferences, **AI Map** can map the donor sequence's models to the models in your layout for you. Review and adjust the suggested mappings before clicking **Import**, as automatic matches are not guaranteed to be correct.

Imports of xLights sequences can also be run from Lua scripts with a saved map file, so that repetitive imports can be automated. See [Run Scripts (Lua and Python)](tools/lua-scripting.md).

### Importing a SuperStar Sequence

Select **Import > Import Effects** and change the file type to **SuperStar File**. Then select the SuperStar sequence file.

![File window with a SuperStar file selected and the file type list marked](<../../.gitbook/assets/image (947).png>)

The **Import SuperStar Sequence** window will then appear. In **Import to model**, select the xLights model to import the SuperStar file onto.

![Import SuperStar Sequence window with the model list marked](<../../.gitbook/assets/import-superstar-dialog.png>)

| Option | What it does |
| --- | --- |
| **Size** | The width and height of the picture. It is only used for SuperStar visualizations. It starts at 12 by 50. |
| **Offset** | Moves the effects sideways or up and down on the model. |
| **Resize images** | How pictures are fitted to the model: **None**, **Exact Width**, **Exact Height**, **Exact Width or Height** or **All**. It starts at **All**. |
| **Layer blending** | How the imported layers are mixed: **Average**, **Normal** or **2 reveals 1**. It starts at **2 reveals 1**. |
| **Time adjustment (ms)** | Moves the effects earlier or later. |

Click **Import**. xLights will create pictures from the SuperStar file. If there are any, it asks for a group name. The pictures are stored inside your sequence under this name. In most cases just keep the name of the SuperStar file, which is already filled in.

![Embedded Image Group window with the group name filled in](<../../.gitbook/assets/import-superstar-image-group.png>)

The SuperStar file will then be imported to the specified model as picture and morph effects.

![Sequencer grid with the layers of picture and morph effects on the model after the import](<../../.gitbook/assets/import-superstar-result.png>)

### Importing a VSA File

The **Import VSA Sequence** window lists the tracks of the file. For each track, choose the model, the channel and the layer it goes to. **Model for all tracks** sets the same model for every track. **Save Mapping...** and **Load Mapping...** keep your choices for the next file.

### Importing a LOR Sequence

Importing a LOR sequence follows the same steps as described above. However, depending on the LOR hardware setup, channel definitions in LOR and correspondingly in xLights need to align. See Coming from LOR in the Tutorials section.

{% content-ref url="../../tutorials/coming-from-lor.md" %}
[coming-from-lor.md](../../tutorials/coming-from-lor.md)
{% endcontent-ref %}

## Import on the iPad

Select **Tools > Import Effects…** and pick the file. The next screen has your donor sequence under **Source** and your own models under **Destination**.

1. Tap a source and a destination, and tap **Map →**. You can't drag names on the iPad. **Unmap** removes a mapping.
2. **Auto Map** maps the names that match. **AI Map** is there when an AI service is set up.
3. Tap **Timing** to choose the timing tracks.
4. Set the options **Erase existing**, **Lock imported**, **Convert render style** and **Faces into sequence**. The last one is only there for xLights sequences.
5. Tap **Apply**.

Other differences:

* **Moving Heads…** converts moving heads as on a computer. In the list, **None** leaves a head out. Tap **Done**, and then **Apply**.
* On a narrow screen, some buttons are in the **More** menu.
* **Save Hints…** and **Load Hints…** take the place of the map files. The iPad reads .xmaphint files only. To use a mapping from the desktop, save it there as .xmaphint.
* SuperStar files have a screen of their own, with the target model, the image size, the layer blending and the image group.
* There is no **Open Original File** and no **Show compare**.
