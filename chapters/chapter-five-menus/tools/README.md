# Tools

## Tools

The Tools menu holds the jobs that sit beside sequencing: testing lights, checking and packaging a sequence, rendering many sequences at once, uploading to controllers, making custom models and collecting logs.

![The Tools menu](<../../../.gitbook/assets/tools-menu.png>)

Seven of these tools also have a button on the Tools toolbar: **Test**, **Check Sequence**, **Package Sequence**, **Batch Render**, **FPP Connect**, **Bulk Controller Upload** and **View Log**.

An item is gray when it cannot be used yet. Several of them need an open sequence.

{% hint style="info" %}
The menu is the same on Windows, Mac and Linux. xSchedule, xCapture, xScanner and xFade are no longer part of this menu: they are separate programs now, each with its own project on the [xLightsSequencer GitHub page](https://github.com/xLightsSequencer).

**Mac:** to open a second copy of xLights, use **File > Open New xLights Instance**.
{% endhint %}

### Tools on the iPad

The iPad app has a **Tools** menu too, but it is not the same list.

| Tool | On the iPad |
| --- | --- |
| Test | **Tools > Test Lights…** |
| Check Sequence | **Tools > Check Sequence…** |
| Cleanup File Locations | **Tools > Cleanup File Locations…** |
| Package Sequence | **Tools > Package Sequence…** |
| Download Sequences/Lyrics | **Tools > Download Sequences / Lyrics…** |
| Batch Render | Not in the Tools menu: it is with the sequence list on the home screen |
| FPP Connect | **Tools > FPP Connect…** |
| Bulk Controller Upload | **Upload All…** in the **+** menu of the controllers list in the Layout Editor |
| Export Models | The share button of the models list in the Layout Editor |
| Export Effects | **Tools > Export Effects…** |
| Export Controller Connections | **Export Connections…** in the **+** menu of the controllers list in the Layout Editor |
| View Log | **Tools > View Log…** |
| Package Log Files | **Tools > Package Logs…** |
| Purge Download Cache, Purge Render Cache | In the **Tools** menu |
| Generate Custom Model | Not there, but the Layout Editor can scan lights with the camera: **Add Model > Map from lights…** |
| Generate AI Image | **Tools > Generate AI Image…** |
| User Lyric Dictionary | **Tools > User Lyric Dictionary…** |
| Search for Show Folders | **Tools > Search for Show Folders…** |
| HinksPix Export, Run Scripts, Generate 2D Path, Remap Custom Model, Generate Lyrics From Data, Generate Moving Head Effects, Convert, Prepare Audio | Desktop only |

### Test

The Test Lights window sends test patterns to your physical lights. You can test a single channel, a model, a group, a controller or the whole show.

![Tools menu with Test marked](<../../../.gitbook/assets/tools-menu-test.png>)

{% content-ref url="test.md" %}
[test.md](test.md)
{% endcontent-ref %}

### Check Sequence

Check Sequence looks for problems in your controllers, your layout and the open sequence. It writes a report with the controller outputs, the channel mappings, the model information and every problem it found, and opens the report in your web browser. The report is a temporary file: use your browser to print or save it if you want to keep it.

![Tools menu with Check Sequence marked](<../../../.gitbook/assets/tools-menu-check-sequence.png>)

{% hint style="warning" %}
**Errors** mean that something is wrong with your setup, layout or sequence and the show will not run correctly. Fix them before you run the sequence from your controllers.

**Warnings** mean that something is unusual, but the show will still run. Check that each one is intended, or correct its cause, before you run the sequence from your controllers.
{% endhint %}

{% hint style="info" %}
**iPad:** the results open inside the app, split into errors, warnings and information. You can turn single checks off there, and export the report.
{% endhint %}

### Cleanup File Locations

Cleanup File Locations copies the files that your show uses from other places on the computer into the show folder, and points xLights at the copies. That covers the house background picture, the files used by models and objects, and the music, videos, pictures and other files of the open sequence. The original files stay where they were.

Run it before you back up, package or share a show, so that nothing is left behind.

![Tools menu with Cleanup File Locations marked](<../../../.gitbook/assets/tools-menu-cleanup-file-locations.png>)

Open a sequence first. Without one, only the background picture and the files of models and objects are handled. Save the sequence and the layout afterwards to keep the new locations.

{% hint style="info" %}
**iPad:** the app first lists the files it will copy. Nothing happens until you tap **Clean Up**, and it cannot be undone.
{% endhint %}

### Package Sequence

Package Sequence puts the open sequence, your layout and controller files, and all the pictures, audio, videos and other files it needs into one file. It is the best way to share a sequence, because the other person gets everything needed to open and render it.

1. Open the sequence and save it. Unsaved changes are not in the package, and xLights warns you if there are any.
2. Select **Tools > Package Sequence**.
3. Choose where to save. The name offered is the sequence name with the ending `.xsqz`, in the show folder. You can also save a `.zip`.
4. If the sequence uses effect symbols, xLights asks whether to turn them into regular effects in the package. Your own sequence stays as it is.

xLights tells you which files it could not include. Files outside the show folder and your media folders are not packaged, so run [Cleanup File Locations](README.md#cleanup-file-locations) first.

To leave out audio or videos, set **Exclude Audio** and **Exclude Videos** on the [Other](../file/settings/other.md) page of the preferences. Leave out music that you may not share.

{% hint style="info" %}
**iPad:** **Include audio** and **Include videos** are choices in the package window itself. **Pack** makes the file and lets you share it.
{% endhint %}

### Download Sequences/Lyrics

This window lists free sequences and lyric tracks from the xLights community and other vendors. You need a show folder first, because downloads are saved there.

![The Download Sequences and Lyrics window](<../../../.gitbook/assets/download-sequences-and-lyrics.png>)

1. Open a vendor and a category in the list on the left, or type in the search box to find a song, an artist or a creator.
2. Select an item to see its details on the right. Depending on the item there are links to its web page, to a video and to a place to buy the music.
3. Click **Download**, or double-click the item. The file is saved in the show folder and the window shows its name.
4. The window stays open for more downloads. Click **Close** when you are done.

The list also has the lyric tracks of the Singing Faces Project. You must be a member of that project to use its files.

If something new is missing from the list, use [Purge Download Cache](README.md#purge-download-cache) and open the window again.

### Batch Render

Batch Render renders and saves many sequences in one go. Use it when a layout change means that all the `.fseq` files must be made again.

<figure><img src="../../../.gitbook/assets/batch-render-dialog.png" alt="The Batch Render window with three sequences ticked"><figcaption></figcaption></figure>

Tick the sequences to render. Click a column title to sort by name, by the date the sequence was changed, or by its last render.

| Option | Description |
| --- | --- |
| **Folder** | Which sequences are listed: all folders (default), the show folder only, or one subfolder. Backup folders are never listed. |
| **Select All**, **Select None** | Tick or clear all the listed sequences. |
| **From FPP Playlist...** | Ticks the sequences of a playlist on an FPP. xLights looks for FPPs on your network and lets you choose the FPP and the playlist. |
| **Force high definition** | Renders at full detail even when Low Definition Render is on (default on). |
| **Check for missing or relocated files** | Also reports files that a sequence cannot find, or found somewhere else (default on). |

Right-click the list for the same choices and a few more: select or deselect the highlighted rows, or select everything in the same folder.

![The right-click menu of the Batch Render list](<../../../.gitbook/assets/batch-render-right-click-menu.png>)

Click **Render** to start. A progress window then shows every sequence with its status, its time and any issues, and how long the rest should take.

* **Stop** ends the run. The sequence being rendered is abandoned and its `.fseq` file is not saved. The ones already finished are kept.
* **Copy Results** copies the list, for example to paste it into a support question.
* The last line shows how many sequences rendered and how many failed.

{% hint style="warning" %}
Look through the **Status** and **Issues** columns when the run ends. A sequence marked **Failed** does not have a new `.fseq` file.
{% endhint %}

{% hint style="info" %}
**iPad:** Batch Render is on the home screen, with the sequence list. It can show only the sequences that are out of date, and include subfolders. Keep xLights in front until it is done: switching to another app may pause the render.
{% endhint %}

### FPP Connect

![The FPP Connect window](<../../../.gitbook/assets/fpp-connect-dialog.png>)

FPP Connect uploads sequences with their music, and your channel and model setup, to one or more Falcon Players (FPP) and to some other controllers that can play sequences by themselves.

{% content-ref url="fpp-connect.md" %}
[fpp-connect.md](fpp-connect.md)
{% endcontent-ref %}

### Bulk Controller Upload

Bulk Controller Upload sends the inputs (such as E1.31 universes) and the port setup of several controllers in one go. The window is called **Upload to Controllers**.

![The Upload to Controllers window](<../../../.gitbook/assets/bulk-controller-upload.png>)

1. Tick the controllers. Each one has a dot: green is online, red is not reachable, gray is not known.
2. Click **Upload**. xLights uploads one controller after another, and the log in the window shows what happens.
3. Check the result shown next to each controller, then click **Close**.

Hold **Escape** to stop after the current controller. Your ticks are remembered for next time.

A controller is only listed when its vendor and model are set on the **Controllers** page of the Layout tab and that model supports uploads. To find one in a long list, type a name, an IP address or a description in **Filter**. Ticked controllers always stay listed.

**Select...**, or a right-click in the list, ticks controllers by kind: the active ones, the ones with Auto Config on, or the ones behind an FPP proxy. To tick several at once, highlight them and tick one of them.

<figure><img src="../../../.gitbook/assets/bulk-controller-upload-select-menu.png" alt="The Select menu with the FPP proxy choices open"><figcaption></figcaption></figure>

### HinksPix Export

HinksPix Export writes the SD card files that HinksPix controllers need to run a show on their own. It can also upload the files over the network. You need at least one controller with the vendor HinksPix on the **Controllers** page of the Layout tab.

![The HinksPix Export window](<../../../.gitbook/assets/hinkspix-export.png>)

The window has three pages.

| Page | What you do there |
| --- | --- |
| **Controllers** | Tick **Include** for each controller. Set its **Mode** (**Master**, **Remote** or **Don't Set**), the **Drive** of its SD card, up to two E1.31 controllers of other makes that it should also run (**Foreign Controller 1** and **2**), and whether it gets the **Audio**. **More...** has commands for a controller that is on the network: set the time, set it to master or remote, and upload schedules, firmware or a file. |
| **Playlists** | **Add** a playlist, then tick its sequences. **Folder** and the subfolder choice limit the list, and the arrows change the order. |
| **Schedule** | For every day choose a playlist, a start time and an end time, and tick **Enabled**. Right-click to copy a day to the other days. |

Then click **Export to SD Card** or **Upload to Controller**. If you put a card in after opening the window, click **Refresh USB Drives**.

### Run Scripts

Run Scripts runs Lua and Python scripts that do repeated jobs in xLights for you.

{% content-ref url="lua-scripting.md" %}
[lua-scripting.md](lua-scripting.md)
{% endcontent-ref %}

![The Run Scripts window](<../../../.gitbook/assets/run-scripts-dialog.png>)

### Export Models

Export Models creates a spreadsheet (.xlsx) with the details of all your models. Select it, then choose a name and a place for the file.

![Tools menu with Export Models highlighted](<../../../.gitbook/assets/tools-menu-export-models.png>)

The spreadsheet has a row for each model with its main settings. More sheets list the groups, the controllers and the total channel and pixel counts. Open it with a spreadsheet program such as Microsoft Excel or [LibreOffice](https://www.libreoffice.org/).

![The exported models open in a spreadsheet program](../../../.gitbook/assets/2022-08-02_20h26_52.png)

### Export Effects

Export Effects creates a CSV file with all the effects in the open sequence. Select it, then choose a name and a place for the file.

The file has a row for each effect: its name, start time, end time, duration, description, the model it is on and the files it uses. After those come summary rows with how often each effect is used and for how long.

![Tools menu with Export Effects highlighted](<../../../.gitbook/assets/tools-menu-export-effects.png>)

### Export Controller Connections

Export Controller Connections creates a spreadsheet (.xlsx) that shows which model is plugged into which port of each controller. Print it as your hookup list.

Choose a name for the file, then tick the extra details you want for each port and model, such as start channels, pixel counts, current and null pixels.

![An exported list of ports with the models on each](<../../../.gitbook/assets/image (66).png>)

### View Log

View Log opens the log that xLights keeps while it runs. It helps to find the cause of a problem, and people may ask for it when you post a question. The newest messages are at the bottom. User names and passwords that are part of a web or controller address are hidden in it.

![Tools menu with View Log highlighted](<../../../.gitbook/assets/tools-menu-view-log.png>)

The log opens in your text editor. The file is `xLights_spdlog.log`, in this folder:

{% tabs %}
{% tab title="Windows" %}
`%APPDATA%\xLights\Logs`

Paste that into the address bar of File Explorer to open the folder.
{% endtab %}

{% tab title="Mac" %}
`~/Library/Containers/org.xlights/Data/Library/Logs` for the App Store version.

In Finder, press **Cmd+Shift+G** and paste the folder. The easier way is **Tools > View Log** or **Tools > Package Log Files**.
{% endtab %}

{% tab title="iPad" %}
**Tools > View Log…** shows the log inside the app, where you can filter it. To send it to someone, use **Tools > Package Logs…**, which opens the share sheet.
{% endtab %}

{% tab title="Linux" %}
`~/.local/state/xLights`, or the `xLights` folder in `$XDG_STATE_HOME` if you have set that.
{% endtab %}
{% endtabs %}

### Package Log Files

Package Log Files collects what the xLights team needs to look into a problem and puts it in one ZIP file. It is much like the file that xLights makes after a crash.

![Tools menu with Package Log Files highlighted](<../../../.gitbook/assets/tools-menu-package-log-files.png>)

Open the sequence with the problem first, then select **Package Log Files**. xLights asks where to save the file. The name offered is `xLightsProblem.zip` in the show folder, and you can change both. Then xLights checks the sequence and makes the file.

![Choosing a name for the ZIP file](../../../.gitbook/assets/2022-08-02_20h29_42.png)

The ZIP file has your controller and layout files, the open sequence, the logs with the results of the check, and lists of your models and effects.

### Purge Download Cache

xLights keeps what it downloads, such as the vendor model lists and the free sequence list, so that windows open faster. Lists are kept until you close xLights (on the iPad for up to a day), and pictures and other files for up to 5 days. Purge Download Cache deletes all of it, so that xLights downloads everything again. Use it when you know that something new is available but xLights does not show it.

### Purge Render Cache

The render cache holds effects that were already rendered, which makes the next render faster. Purge Render Cache deletes it, so that every effect is rendered again. Use it when an effect keeps showing an old result.

### Generate 2D Path

Draw a path here and save it as two value curves, one for X and one for Y. Effects that move, such as Shapes, can then follow the path.

![The Generate 2D Path window](<../../../.gitbook/assets/generate-2d-path.png>)

* Double-click an empty spot to add a point at the end of the path. Double-click a line to add a point there.
* Drag a point to move it.
* Press **Delete** to remove the selected point.
* Press **Ctrl+Z** (**Cmd+Z** on a Mac) to undo.

| Option | Description |
| --- | --- |
| **Background image** | A picture to trace. It is not saved with the path. |
| **Image visibility** | How strongly the picture shows (0 to 100, default 20). |
| **Flip Left to Right**, **Flip Top to Bottom**, **Rotate** | Turn the whole path. |
| **Open...** | Opens a path that you saved before. |
| **Save as Value Curves...** | Saves the path as two value curve files (.xvc). |

![The two value curve files, one for X and one for Y](<../../../.gitbook/assets/image (1100).png>)

To use the path, load the X file into the X value curve of the effect and the Y file into its Y value curve. See [Value Curves](../../chapter-four-sequencer/value-curves.md).

### Generate Custom Model

Generate Custom Model makes a custom model from your real prop. It can work from a video or a photo, or scan the lights with a camera connected to the computer or to the network.

![Tools menu with Generate Custom Model highlighted](<../../../.gitbook/assets/tools-menu-generate-custom-model.png>)

{% embed url="https://youtu.be/PrvqctYHC7I?si=-B5vEklLsqp1y6Av" %}

{% content-ref url="generate-custom-model.md" %}
[generate-custom-model.md](generate-custom-model.md)
{% endcontent-ref %}

### Remap Custom Models

Use **Tools > Remap Custom Model** when you have a custom model with good faces, states and submodels, but your own prop is wired in a different order. It copies them to a model with your wiring.

![The Remap Custom Model window](<../../../.gitbook/assets/remap-custom-model.png>)

1. In **Faces, states and submodels from**, choose the `.xmodel` file that has the faces, states and submodels you want.
2. In **Wiring from**, choose the `.xmodel` file with your wiring. Both models must have the same size and the same pixel positions.
3. Click **Generate**. Any faces, states and submodels that were in the wiring file are not kept.

The result is a new file with `_REMAP` added to its name. Your two files are not changed. Import the new file on the Layout tab.

### Generate AI Image

Generate AI Image makes a picture from a description, for example for the Pictures effect. You need an AI service that can make images, set up on the [Services](../file/settings/services.md) page of the preferences. Without one, xLights shows a message instead of the window.

1. If you have several services, choose one.
2. Describe the picture in **Prompt** and set the **Options**, which depend on the service.
3. Click **Generate**. It can take a minute.
4. Change the picture if you need to: **Resize...** sets a new size, **Crop** keeps the part that you dragged over, and **Reset** goes back to the generated picture.
5. Click **Save...** to save it as a .png file.

### Generate Lyrics From Data

This tool turns old singing face data into a lyric timing track with phonemes. The data usually comes from a sequence made for singing faces with 7 or 8 channels, such as an LOR .lms or .las file, that you have added as a data layer.

![The Generate Lyrics From Data window](<../../../.gitbook/assets/generate-lyrics-from-data.png>)

1. Add the data layer and render the sequence. The tool reads rendered data.
2. Type a **Track name**.
3. Set **First channel (absolute)** to the first channel of the face.
4. For each mouth position, type which nodes light up, counted from the first channel. If two mouths use the same nodes, only the first of them is used.
5. Click **Generate**.

**Save Mapping...** and **Load Mapping...** keep the table for the next song.

{% embed url="https://www.youtube.com/watch?v=iYFGEfJiCB4" %}

### Generate Moving Head Effects

Generate Moving Head Effects adds a set of moving head effects that follow the bars and sections of your song.

{% content-ref url="generate-moving-head-effects.md" %}
[generate-moving-head-effects.md](generate-moving-head-effects.md)
{% endcontent-ref %}

### Convert

Convert turns a sequence file from one program into the format of another, or into the `.fseq` format that a Falcon Player (FPP) on a Raspberry Pi or BeagleBone Black plays.

![Tools menu with Convert highlighted](<../../../.gitbook/assets/tools-menu-convert.png>)

{% content-ref url="convert.md" %}
[convert.md](convert.md)
{% endcontent-ref %}

{% hint style="warning" %}
Do not use this to turn a file into an xLights sequence. Use a data layer or the **Import** menu for that.
{% endhint %}

### Prepare Audio

Prepare Audio builds a new audio file from a cut list: it can cut parts out of a song or join several songs.

1. Select **Tools > Prepare Audio** and choose the cut list, either a Reaper project (.rpp) or an .xaudio file.
2. xLights looks for each song next to that file. If one is missing, it asks you to choose your own copy.
3. xLights writes the new audio file, and asks first if a file with that name exists.

All the songs in the list must have the same sample rate.

{% hint style="info" %}
**Mac:** xLights writes .m4a files. If the cut list asks for an .mp3 file, you get an .m4a file instead. Windows and Linux write either format.
{% endhint %}

### User Lyric Dictionary

The user dictionary holds words that xLights cannot break down into phonemes, such as names. It is saved in the show folder and used together with the built-in dictionaries when you break lyrics down.

![The Lyric Dictionary window](<../../../.gitbook/assets/lyric-dictionary.png>)

1. Type the new word in **Word**.
2. In **Sounds like**, type one or more known words that sound like it, separated by spaces. xLights suggests words while you type, and **Phonemes** shows the result.
3. Click **Add**. If xLights already knows the word, it asks before replacing it.
4. Click **Save**.

To change a word in the **Your words** table, double-click its phonemes. Select a word and click **Delete** to remove it.

{% hint style="info" %}
**iPad:** you type the phonemes yourself, separated by spaces. There is no **Sounds like** box.
{% endhint %}

### Search for Show Folders

This window finds show folders that you used on this computer before. It reads them from the xLights log files and shows how often each one was opened. Select a folder and click **Switch to Folder**, or **Switch for This Session** to use it only until you close xLights.

{% hint style="info" %}
**iPad:** tap **Choose Folder to Scan…** and pick a folder. xLights lists every show folder inside it, and you tap one to switch.
{% endhint %}

### End Automation Edit Sessions

Ends every edit session you allowed for scripts and AI assistants that control xLights through the automation port. It also ends the permission of a web page, program or computer that you allowed to control xLights. Their changes stay and can still be undone. It does nothing while nothing is allowed.

{% hint style="info" %}
**iPad:** the button is in **Settings > Automation**, under **Connection**. It shows only while something is allowed to edit.
{% endhint %}

{% content-ref url="automation-and-ai-assistants.md" %}
[automation-and-ai-assistants.md](automation-and-ai-assistants.md)
{% endcontent-ref %}
