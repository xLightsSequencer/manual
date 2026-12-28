# Singing Faces

## Singing Faces

This section describes how to make faces sing in xLights. You add the lyrics of the song to a timing track, xLights breaks the phrases down into words and then into phonemes (the sounds of the words), and the Faces effect shows the matching mouth shapes. It works on faces built from lights (Coro faces) and with images on a matrix or Mega Tree. You don't need another program, such as Papagayo.

There are three parts to it:

1. Tell xLights which lights, or which images, make each mouth shape. This is the [face definition](#face-definition).
2. Make a [timing track](#timing-tracks) with the phrases, words and phonemes.
3. Put a Faces effect on the model and select the timing track. See [Breakdown Words](#breakdown-words).

{% hint style="info" %}
**iPad:** All three parts work on the iPad, but the screens are different. Each section below says where to look.
{% endhint %}

### Face Definition

On the **Layout** tab, select the singing face model. Then click the **...** button of the **Faces** property. The number after **Faces** is the number of face definitions the model has.

![Faces property of a model with its ... button](<../../../.gitbook/assets/layout-faces-property.png>)

The **Model Definitions** window opens on its **Faces** tab. The other tabs hold the states and submodels of the same model. The preview on the right shows which nodes the selected row lights up.

![Faces tab of the Model Definitions window](<../../../.gitbook/assets/layout-face-definition-window.png>)

The **Name** list shows the selected face definition. If the list is empty, the model has no face definition yet.

![Name list with the Add, More... and Delete buttons](<../../../.gitbook/assets/layout-face-name-row.png>)

Click **Add** to create a new face definition, and enter a name for it.

![Prompt for the name of a new face definition](<../../../.gitbook/assets/layout-face-new-name.png>)

**Delete** deletes the selected face definition. xLights asks first.

![Question before a face definition is deleted](<../../../.gitbook/assets/layout-face-delete.png>)

Click **More...** for the other things you can do with a face definition.

![More... menu of the Faces tab](<../../../.gitbook/assets/layout-face-more-menu.png>)

| Menu item                         | What it does                                                                                                                          |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Copy**                          | Makes a copy of the selected face definition.                                                                                         |
| **Rename**                        | Changes its name.                                                                                                                     |
| **Delete**                        | Deletes it, like the **Delete** button.                                                                                               |
| **Import From Model**             | Copies the face definitions of another model in your layout.                                                                          |
| **Import From File**              | Copies the face definitions from an xLights model file (.xmodel), for example one from the vendor of your face.                       |
| **Export Faces To Other Model(s)** | Copies the face definitions to other models. This replaces all face definitions those models have, and it cannot be undone.           |
| **Shift Nodes**                   | Moves all node numbers up or down, for example after you add a node at the start of the string. Only for **Node Ranges**. |
| **Reverse Nodes**                 | Reverses the node numbers, for a face that is wired from the other end. Only for **Node Ranges**. |

If an imported face has the same name as one you already have, xLights asks whether to override it. If you answer **No**, the new one gets a number after its name.

The list below **Name** selects the type of face definition. There are three types. When you click **Add**, xLights selects the type that fits the model, and you can change it. Do this before you fill in the face, because changing the type clears what you entered.

![List with the three types of face definition](<../../../.gitbook/assets/layout-face-type-list.png>)

| Type         | Use Case                                                                   |
| ------------ | -------------------------------------------------------------------------- |
| Single Nodes | Coro faces with LED lights or dumb RGB nodes, such as 7/8 channel LOR faces |
| Node Ranges  | Coro faces with smart RGB pixels, such as Boscoyo singing faces            |
| Matrix       | Smart RGB pixel, P5 and P10 matrices, and Mega Trees                       |

Many models you download from a vendor already have a face definition.

{% hint style="info" %}
**iPad:** Go to **Tools > Edit Layout…**, select the model and tap **Faces**. Tap a face definition to change it, or swipe to delete it. The editor shows the parts of the face as a list of names and values. Type other node numbers, or tap the hand button to pick the nodes on the model. Tap **Save** when you are done. Make new face definitions in the desktop app. The iPad editor has no choice for the type of face, and the mouth shapes under **Suggested keys** don't have the names that the Faces effect looks for.
{% endhint %}

## Single Node

For each phoneme (mouth shape), click the **Nodes** cell to select it. Then click it again to open the list, and select the nodes that will be turned on. To select more than one, hold down **Ctrl** (**Cmd** on a Mac) while you click.

![Node list open for one of the mouth shapes](<../../../.gitbook/assets/layout-face-single-nodes.png>)

If you tick **Force custom colors**, a **Color** column appears and each row can have its own color. The face then always uses these colors, and not the colors of the effect. If you untick it again, the colors are cleared.

![Force custom colors ticked and a blue color for the face outline](<../../../.gitbook/assets/layout-face-single-nodes-colors.png>)

Double-click a cell in the **Color** column to select the color.

![Color window of Windows](<../../../.gitbook/assets/image (440).png>)

## Node Ranges

If you select **Node Ranges**, the window looks like this.

![Node Ranges face definition without nodes](<../../../.gitbook/assets/layout-face-node-ranges.png>)

Type the node numbers (pixel numbers) that are turned on for each row, for example "1-12,24-30". You can also draw over the nodes in the preview on the right to add them to the selected row. Hold **Shift** while you draw to take nodes out. Double-click a single node to add it or take it out again.

| Row                                      | When its nodes are on                                                                                                           |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Face Outline**, **Face Outline 2**     | When the Faces effect has **Show outline** ticked. Use the second one for a part that needs another color, such as a hat.      |
| **Mouth - AI** to **Mouth - WQ**         | While that sound is sung. **Mouth - rest** is the closed mouth between words.                                                   |
| **Eyes - Open**, **Eyes - Closed**       | Depending on the eyes setting of the effect. Rows 2 and 3 are for more parts of the eyes with other colors.                    |
| **Mouth - AI 2** to **Mouth - WQ 2**     | Together with the first mouth row, for a part of the mouth in another color, such as teeth. Shown with **Force custom colors**. |

The other controls of this page:

| Control                            | What it does                                                                                                      |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Force custom colors**            | Gives each row its own color. See below.                                                                          |
| **Output to lights**               | Shows what you select on the real lights, so you can find the right nodes on your prop.                           |
| **Use states as outline**          | Shows a state definition of the model in the preview, to see it together with the face. It is not saved with the face. To light a state as the outline in a sequence, use **Use State as outline** in the Faces effect. |
| **Outline**, **Eyes**, **Mouth**   | Select what the preview shows, so you can check a complete face.                                                  |

Double-click the **Nodes** cell or the name of a row to open the **Select Nodes** window.

![Select Nodes window for the face outline](<../../../.gitbook/assets/layout-face-select-nodes.png>)

Click and drag over the nodes you want for this row. Drag over them again, or double-click one, to take them out.

![Nodes selected by dragging](<../../../.gitbook/assets/layout-face-select-nodes-drag.png>)

The controls on the left help you with it:

| Control                              | What it does                                                                                                      |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------- |
| **Select All**, **Select None**, **Invert** | Selects all nodes, no nodes, or the ones that are not selected now.                                        |
| **From File...**                     | Selects the nodes that are covered by the shape of a custom model in an .xmodel file.                             |
| **Zoom**                             | Makes the grid larger or smaller.                                                                                 |
| **Image**, **Fade image**, **Show image** | Shows a picture behind the nodes, to help you find them. The picture is not saved with the face.             |
| **Output to lights**                 | Shows the selected nodes on the real lights.                                                                      |

Click **OK** when you are done selecting the nodes for the current row.

If the model has submodels, you can use their nodes. Right-click a cell and select **Import SubModel**, then select one or more submodels. Their nodes replace the nodes that were in the cell.

![Import SubModel in the right-click menu of a cell](<../../../.gitbook/assets/layout-face-import-submodel.png>)

If you tick **Force custom colors**, each row can have its own color. The face then always uses these colors, and not the colors of the effect. Double-click a cell in the **Color** column to select the color. To change several rows at once, select the rows by their names, right-click and select **Bulk Color Change...**.

![Face outline in yellow and mouth shapes in red](<../../../.gitbook/assets/layout-face-node-ranges-colors.png>)

## Matrix

A matrix face uses an image for each mouth shape. If you select **Matrix**, the window looks like this.

![Matrix face definition with an image for each mouth shape](<../../../.gitbook/assets/layout-face-matrix.png>)

For each mouth shape, double-click the cell in the **Eyes Open** column and select the image file. You can select another image in the **Eyes Closed** column. If you leave it empty, the image with the eyes open is used.

If your files are named after the mouth shapes, for example bulb_AI.png, bulb_E.png and bulb_etc.png, you only have to select one of them. xLights fills in the others when it finds them in the same folder.

An image that xLights can't find is shown in red.

If you don't have images, click **Download Images**.

![Download Images button](<../../../.gitbook/assets/layout-face-download-images-button.png>)

This shows a list of singing face images that other users have shared. Type in the search box to find one. While **Only faces that fit this matrix** is ticked, faces that need a larger matrix are left out. Select a face and click **Insert Face**. xLights downloads the images to the DownloadedFaces folder in your show folder and fills in the face definition.

![Download a Matrix Face window with a face selected](<../../../.gitbook/assets/layout-face-download.png>)

{% hint style="warning" %}
Pay attention to the image resolution compared to the matrix resolution. A high resolution image will not scale well to a low resolution matrix.
{% endhint %}

Then select the **Image placement**:

* **Centered** shows the image in its own size, in the center of the matrix. If the image is larger than the matrix, its edges are cut off.
* **Scaled** stretches the image to the width and height of the matrix.
* **Scale Keep Aspect Ratio** makes the image as large as fits, without stretching it out of shape.
* **Scale Keep Aspect Ratio Crop** fills the whole matrix without stretching the image out of shape, and cuts off what doesn't fit.

The list shows **Centered** for a new face, but the images are stretched as with **Scaled** until you select something. If you want **Centered**, select another choice first and then **Centered**.

![Image placement list](<../../../.gitbook/assets/layout-face-image-placement.png>)

{% hint style="danger" %}
Images used for pictures and faces use the location you selected when you added the image. If an image is no longer there, xLights tries to find it.

If the images are in your show folder, or in a folder inside it, they will be found. In other cases the new location may not be detected.
{% endhint %}

You can also store matrix faces in a sequence, instead of in each model. Any matrix in that sequence can then use them. On the desktop they are on the **Faces** tab of **File > Sequence Settings**. On the iPad they are on the **Faces** tab of **Sequence Settings…**. This is also the way to choose the images of a matrix face on the iPad.

## Timing Tracks

Next, add a timing track for the lyrics. In the sequencer, right-click the heading of a timing track (the colored part on the left of the row) and select **Add Timing Track**.

![Add Timing Track in the right-click menu of a timing track heading](<../../../.gitbook/assets/sequencer-add-timing-track-menu.png>)

Select the type **Empty** and click **OK** to add it.

![Add Timing Track window with the type Empty](<../../../.gitbook/assets/sequencer-add-timing-track-empty.png>)

Right-click the name of the new timing track and select **Rename Timing Track**. Change it to something meaningful, such as 'Lyrics' or 'Main Vocals'.

If you have more than one voice, repeat this for the second voice.

{% hint style="info" %}
**iPad:** Tap **View** at the top left of the grid and select **Add Timing Track…**. For most other commands in this section, touch and hold the heading of the timing track, or touch and hold a mark.
{% endhint %}

## Importing Phrases

#### Phrases/Lyrics for Voice 1

Select the timing track ('Lyrics') and, for clarity, deselect any others. There are several ways to get the phrases into the timing track. They all start by right-clicking the heading of the timing track.

**Import the lyrics as text**

1. Obtain the lyrics from the internet or elsewhere, and copy them. Put one phrase on each line.
2. Right-click the heading and select **Import Lyrics**.
3. Paste or type the lyrics into the window.
4. Set **Start (seconds)** to the time the singing starts and **End (seconds)** to the time it ends.
5. Click **Import**. The phrases are spread evenly between these times. Then drag the marks to where each phrase is sung.

**Search for the lyrics online**

Select **Search for Lyrics Online...**, check the song and artist in the search box and click **Search**. Select a result and click **Use Lyrics**. Results marked as synced have the time of each line, so the phrases land in the right place. Other results are spread evenly, like imported text.

{% hint style="warning" %}
Importing or searching for lyrics replaces everything that is on this timing track.
{% endhint %}

**Let an AI service listen to the song**

Select **AI Speech 2 Lyrics**. A speech-to-text service listens to the audio, and the words it hears are put on a new timing track with the name AutoGen, with one mark for each word. You only see this item when the sequence has audio and a service that can do this is set up in the [Services preferences](../../chapter-five-menus/file/settings/services.md). It uses the audio track that is selected in the waveform, and a track with only the vocals works better than the whole song.

{% hint style="info" %}
**iPad:** Touch and hold the heading of the timing track for **Import Lyrics…** and **Speech to Lyrics…**. To search online, tap **View > Add Timing Track…** and select **Search Lyrics Online (LRCLIB)**. Services are set up in **Tools > AI Services…**.
{% endhint %}

{% hint style="info" %}
You can also import an entire timing track that another person has exported, with the phrases, words and phonemes in it. Right-click the heading and select **Import Timing Track**, then select the .xtiming file. Subtitle files (.srt), Papagayo files (.pgo) and timing files of other sequencers work too. To share your own lyrics, select **Export Timing Track**.
{% endhint %}

#### Using timing marks

Play through the song at regular or reduced speed, and press the **t** key at the beginning of each phrase to add a timing mark. Then hold **Shift** and double-click between two timing marks. In the window that opens, type or paste the words that are sung between these marks, and click **OK**.

![Label window for a phrase between two timing marks](<../../../.gitbook/assets/sequencer-lyrics-edit-label.png>)

Repeat this for as many phrases as you need. You can also do one phrase at a time.

{% hint style="info" %}
Without **Shift**, a double-click plays that part of the song. To swap the two, set **Double Click Mode** to **Edit Text** on the **Effects Grid** page of the preferences.
{% endhint %}

{% hint style="info" %}
**iPad:** Touch and hold a mark and select **Rename Mark** to enter the words. A double-tap plays the mark.
{% endhint %}

### Breakdown Phrases

To break down all the phrases into words, right-click the heading of the timing track and select **Breakdown Phrases**.

To do this in sections, right-click a phrase and select **Breakdown Phrase**. If you select several phrases first, the menu has **Breakdown Selected Phrases**.

![Breakdown Phrase in the right-click menu of a phrase](<../../../.gitbook/assets/sequencer-breakdown-phrase-menu.png>)

The words appear in a new row just below the phrases.

![Phrase broken down into words](<../../../.gitbook/assets/sequencer-lyrics-words.png>)

{% hint style="warning" %}
If you break down all phrases again later, the words and phonemes you have now are deleted. The same goes for the phonemes when you break down all words again. The desktop app asks first. The iPad doesn't.
{% endhint %}

### Breakdown Words

To break down all the words into phonemes, right-click the heading of the timing track and select **Breakdown Words**.

To do this in sections, right-click a word and select **Breakdown Word**. If you select several words first, the menu has **Breakdown Selected Words**.

{% hint style="info" %}
The first time you do this in a session, it can take a moment, because xLights loads its dictionaries.
{% endhint %}

The phonemes appear in a new row just below the words.

![Phrase broken down into words and phonemes](<../../../.gitbook/assets/sequencer-lyrics-phonemes.png>)

Zoom in to see the words and phonemes more clearly. Drag the marks of the words to align them with the song. You also need to drag the marks of the phonemes separately.

If you wish to start again with a word, right-click it and select **Breakdown Word**. To remove all phonemes, right-click the heading of the phonemes row and select **Remove Phonemes**. To remove the words too, right-click the heading of the phrases row and select **Remove Words and Phonemes**, or **Remove Words** if there are no phonemes yet.

To make the lights of the mouth shimmer while a sound is held, right-click the phonemes and select **Add "-shimmer"**.

Then drag the Faces effect from the effects toolbar to the row of your singing face model, and make it as long as the phrases.

{% hint style="success" %}
Ensure that the color selected in the Color window is correct for your model definition (white is the most common setting). If the face definition has **Force custom colors** ticked, the colors of the effect are not used.
{% endhint %}

In the Effect Settings window, under **Mouth Movements**, select **Timing Track** and then your timing track ('Lyrics'). Only timing tracks with phrases, words and phonemes are in the list. **Face Definition** starts with the first face definition of the model.

![Faces effect settings with the Lyrics timing track selected](<../../../.gitbook/assets/sequencer-faces-effect-settings.png>)

{% hint style="success" %}
If the name of the timing track does not appear in the list, first check that you have broken down the words. If it has phonemes, click another effect and then return to the Faces effect to refresh the list.
{% endhint %}

Other settings you will often use:

* **Show outline** turns on the outline of the face while the effect is present.
* **State**, under the eyes settings, keeps the eyes **Open** or **Closed**, or turns them off. With **Auto** the eyes blink every few seconds while the mouth is at rest.
* **Suppress when not singing** hides the face when there are no lyrics.

All settings are described on the [Faces effect page](../../../effects/off/faces.md).

The mouth movements should appear automatically on the model.

![Faces effect on the grid with the mouth shapes below it](<../../../.gitbook/assets/sequencer-faces-effect-on-grid.png>)

Repeat the process for the next phrase or group of phrases.

{% hint style="info" %}
**iPad:** Touch and hold the heading for **Breakdown Phrases** and **Breakdown Words**. Touch and hold a mark for **Breakdown This Phrase**, **Breakdown This Word** and **Add -shimmer Suffix**.
{% endhint %}

### Phrases / Lyrics for Voice 2

Similarly, repeat this for the next voice with another model ('Singing Face 2') and the next timing track ('Lyrics 2'). When you drop the Faces effect on the sequencer grid, select the second timing track ('Lyrics 2') in the effect settings and proceed as described for Voice 1.

{% hint style="success" %}
Two faces can sing the same words, for example in the chorus. Put a Faces effect on the model of the second voice ('Singing Face 2') for that part of the song, and select the first timing track ('Lyrics') in its settings.
{% endhint %}

### Checking for Unknown words in the dictionary

This step will help you find words that xLights does not have in its dictionaries.

As you break down words, you may see that there are no phonemes in the timing track for one of them, as shown below.

![Word without phonemes below it](<../../../.gitbook/assets/sequencer-word-without-phonemes.png>)

There are no pink phonemes below the word 'zorblax'. This means that the word is not in the xLights dictionaries. To add it, use **Tools > User Lyric Dictionary**, and then break down the word again.

{% content-ref url="adding-word-to-user-dictionary.md" %}
[adding-word-to-user-dictionary.md](adding-word-to-user-dictionary.md)
{% endcontent-ref %}

### Lyrics in other languages

xLights comes with English dictionaries. If you add a dictionary for another language, **Breakdown Words** and **Breakdown Word** become submenus where you select the language. **Automatic** finds the language of each phrase by itself. See [Dictionaries for other languages](adding-word-to-user-dictionary.md#dictionaries-for-other-languages).

### Importing Papagayo files

This section describes how to import a Papagayo (.pgo) file into xLights as a timing track, so you can edit and adjust it.

On the **Sequencer** tab, create a new musical sequence or open an existing one. Then right-click the heading of a timing track and select **Import Timing Track**.

![Import Timing Track in the right-click menu of a timing track heading](<../../../.gitbook/assets/sequencer-import-timing-track-menu.png>)

Browse to the location of the Papagayo file and select it.

![File window with a Papagayo file](../../../.gitbook/assets/base646abc6c68a8d32b62.png)

Specify the number of frames to offset the data by. Due to a performance limitation in the Papagayo software, a sequence often had to be broken up into segments. In that case the second segment has to be offset by the number of frames of the first segment.

![Prompt for the number of frames to offset the data by](../../../.gitbook/assets/base645a6cec02a5d7dc53.png)

For the first segment the offset is zero. Click **OK**.

xLights creates a timing track with phrases, words and phonemes for each voice in the file. You can edit, move and adjust them in the same way as ones you created in xLights.

![Imported timing track Voice 1 with phrases, words and phonemes](<../../../.gitbook/assets/sequencer-papagayo-voice-1.png>)

{% hint style="info" %}
**iPad:** Open **Sequence Settings…**, go to the **Timings** tab, select **Papagayo (.pgo)** as the format and tap **Import…**. To save a timing track as a Papagayo file, touch and hold its heading and select **Export as Papagayo (.pgo)…**.
{% endhint %}

The following image shows a snippet of what the file contains. The 4th line contains the total number of frames and the 5th line has the number of voices in the file, followed by the details for each voice.

![Papagayo file in a text editor](../../../.gitbook/assets/base64a0221d1404e750b6.png)
