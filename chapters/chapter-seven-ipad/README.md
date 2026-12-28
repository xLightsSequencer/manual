# xLights for iPad

xLights for iPad is the full sequencer in an app you control by touch. It opens the same show folder and the same sequence files as xLights on Windows, macOS and Linux, and it uses the same render engine and the same effects.

It is good for:

* Sequencing away from your desk
* Laying out and adjusting models while you stand in front of the house
* Mapping a prop with the iPad camera
* Testing lights in the yard
* Rendering sequences and sending them to a Falcon Player (FPP)

It does not replace a computer for everything. Read [What you still need a computer for](#what-you-still-need-a-computer-for) before you plan a season around it.

## What You Need

* An iPad with iPadOS 26 or later. The app does not run on an iPhone.
* xLights from the [App Store](https://apps.apple.com/us/app/xlights/id1137297689). Updates also come from the App Store.
* A show folder. You can use the one from your computer or start a new one. See [Show Folder and Settings](show-folder-and-settings.md).

A keyboard, trackpad and Apple Pencil all work, but none of them is required.

### Permissions

iPadOS asks before the app may use these. If you said no, change it in the iPadOS **Settings** app, on the page for xLights.

| Permission         | Needed for                                                                       |
| ------------------ | -------------------------------------------------------------------------------- |
| Local Network      | Finding, testing and uploading to controllers, and sending output to your lights |
| Camera             | [Map from lights](layout-editor.md#map-from-lights)                              |
| Speech Recognition | Turning vocals into lyrics. This runs on the iPad.                               |

{% hint style="warning" %}
If no controller is found and nothing lights up, check the Local Network permission first.
{% endhint %}

## The Main Screens

### Sequence List

![The Sequences screen with recent sequences, the sequences in the show folder and the buttons at the top right](<../../.gitbook/assets/ipad-sequence-list.png>)

The app opens on **Sequences**. Tap a sequence to open it.

| Where             | What it does                                                                                    |
| ----------------- | ----------------------------------------------------------------------------------------------- |
| **+**             | Starts a new sequence                                                                           |
| Stacked squares   | Opens **Batch Render**                                                                          |
| Folder with gear  | Opens **Settings**, where you choose the show folder                                            |
| **...** (top left) | Sorts the list by name, by date modified, by date rendered, or with out of date sequences first |

**Recent** holds the sequences you opened last. Swipe a row to remove it from **Recent**. **In This Show Folder** lists every sequence in the show folder and its subfolders. Folders named Backup are skipped.

Each row shows when the sequence was last changed and last rendered. **Out of date** or **Not rendered** in orange means the sequence needs rendering before you send it to a player.

### Sequencer

![An open sequence with the toolbar at the top, the previews, the effects grid, the inspector on the right and the effect icons at the bottom](<../../.gitbook/assets/ipad-sequencer-overview.png>)

Opening a sequence takes you to the sequencer. From top to bottom you have the toolbar, the **Model Preview** and **House Preview**, the timeline and waveform, the effects grid, and the row of effect icons. The inspector on the right holds the settings of the selected effect. See [Sequencing on the iPad](sequencing.md).

### Layout Editor

The Layout Editor does the work of the desktop **Layout** tab, with its **Models**, **Groups** and **Controllers** pages. Open it with **Tools > Edit Layout...**. See [Layout Editor on the iPad](layout-editor.md) and [Controllers, Testing and Playback on the iPad](controllers-and-playback.md).

## The Menu Bar

Many commands are only in the menu bar. Swipe down from the top edge of the screen to show it. With a trackpad or mouse, move the pointer to the top of the screen.

If no menu bar appears, open the iPadOS **Settings** app and check **Multitasking & Gestures**. The menu bar is not there with **Full Screen Apps**. Turn off **Automatically Show And Hide Menu Bar** to keep it on the screen all the time.

![The iPadOS menu bar with the Tools menu open](<../../.gitbook/assets/ipad-tools-menu.png>)

This is where to find the things you know from the desktop.

| On the desktop                                  | On the iPad                                                                |
| ----------------------------------------------- | -------------------------------------------------------------------------- |
| **File > New Sequence**                         | **+** on the sequence list                                                 |
| **File > Open Sequence**                        | Tap the sequence in the list                                               |
| **File > Select Show Folder**                   | **Settings**, under **Show Folder**                                          |
| **File > Preferences**                          | **Settings**, the **View:** button above the row names, **Sequence Settings**, and **Tools > AI Services...** |
| **File > Sequence Settings**                    | **File > Sequence Settings...** or the gear in the toolbar                 |
| **File > Backup**, **File > Restore Backup**    | **File > Back Up Show Folder...**, **File > Restore Backup...**            |
| **File > Export House Preview Video**           | **Tools > Export House Preview...**                                        |
| **File > Key bindings**                         | **Help > Key Bindings...** (a list to read, not to change)                 |
| **Edit > Effect Symbol Library**                | **Tools > Effect Symbols...**                                              |
| **Controllers** page of the **Layout** tab      | **Tools > Edit Layout...**, then **Controllers**                           |
| **Layout** tab                                  | **Tools > Edit Layout...**                                                 |
| **Tools > Test**                                | **Tools > Test Lights...**                                                 |
| **Tools > Batch Render**                        | Stacked squares button on the sequence list                                |
| **Tools > FPP Connect**                         | **Tools > FPP Connect...**                                                 |
| **Tools > Bulk Controller Upload**              | **Upload All...** in the **+** menu of the **Controllers** list            |
| **Tools > Export Controller Connections**       | **Export Connections...** in the same menu                                 |
| **Import > Import Effects**                     | **Tools > Import Effects...**                                              |
| **View > Windows > Display Elements**           | **View > Edit Display Elements...**                                        |
| **View > Windows > Effect Presets**             | Touch and hold an effect, then **Manage Presets...**                       |
| **View > Windows > Jukebox**                    | **View > Jukebox...**                                                      |
| **View > Windows > Find Effect Data**           | **Tools > Find Effect Data...**                                            |
| **Audio** menu, playback speeds                 | **Playback > Speed**                                                       |
| **Audio** menu, volume                          | Volume control in the toolbar                                              |

These have the same name and menu on both: **Tools > Check Sequence**, **Tools > Cleanup File Locations**, **Tools > Package Sequence**, **Tools > Download Sequences/Lyrics**, **Tools > Search for Show Folders**, **Tools > Export Effects**, **Tools > User Lyric Dictionary**, **Tools > View Log**, **Tools > Purge Render Cache** and **Tools > Purge Download Cache**.

{% hint style="info" %}
If a menu closes as soon as it opens, tap an empty spot in the grid to clear the selection, and open the menu again. This can happen while the preview of a selected effect plays.
{% endhint %}

## iPad and Desktop Compared

| Task                                          | iPad    | Notes                                                                                              |
| --------------------------------------------- | ------- | -------------------------------------------------------------------------------------------------- |
| Open, edit and save sequences                 | Yes     | Same files as the desktop                                                                          |
| All effects, layers, value curves, presets    | Yes     |                                                                                                    |
| Timing tracks, lyrics, singing faces          | Yes     | Matrix faces are set per sequence, in **Sequence Settings**                                        |
| Beat, tempo and chord detection               | Partly  | Built-in detection is available. VAMP plugins are not.                                             |
| Import effects from other sequences           | Yes     | xLights, LOR, HLS and Vixen files. See [Import Effects](sequencing.md#import-effects).             |
| Create and edit models, groups and submodels  | Yes     |                                                                                                    |
| Faces and states                              | Partly  | Simpler editor. The full one is on the desktop.                                                    |
| Map a prop with a camera                      | Yes     | **Map from lights** works live with an FPP                                                         |
| Set up Ethernet controllers                   | Yes     | E1.31, Art-Net, DDP and the other network protocols                                                |
| USB and serial output                         | No      | You can edit the settings, but the iPad cannot send to the port                                    |
| Upload to FPP and WLED based controllers      | Yes     | Any controller marked with a green shield                                                          |
| Upload to Falcon and other closed controllers | No      | Use a computer or the controller's web page                                                        |
| Test lights                                   | Yes     | Network controllers only                                                                           |
| Play a sequence to the lights                 | Yes     | Only while the app stays in front                                                                  |
| Batch Render and FPP Connect                  | Yes     |                                                                                                    |
| Unattended or scheduled shows                 | No      | Use an FPP or another player                                                                       |

## What You Still Need a Computer For

| Task                                                                         | Do this instead                                                     |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Output to USB, serial or DMX dongles                                         | xLights on a computer, or a network controller                      |
| Upload to Falcon, Advatek, SanDevices, HinksPix and other closed firmware    | xLights on a computer. The iPad still outputs to these controllers. |
| **Generate Custom Model** from a video or photo                              | A computer, or [Map from lights](layout-editor.md#map-from-lights)  |
| **Convert** old sequence formats                                             | [Convert](../chapter-five-menus/tools/convert.md) on a computer     |
| Data layers in a sequence                                                    | Render that sequence on a computer. The iPad leaves them out.       |
| VAMP plugins and **Polyphonic Transcription**                                | A computer                                                          |
| [Run Scripts](../chapter-five-menus/tools/lua-scripting.md) and command line rendering | A computer                                                    |
| Change keyboard shortcuts                                                    | A computer. Shortcuts on the iPad are fixed.                        |
| **Color Replace**, the **Shift** commands and the Command Palette            | A computer                                                          |
| Make an [effect symbol](../chapter-four-sequencer/effect-symbols.md), or link effects to one | A computer. You can rename, delete and convert symbols on the iPad. |
| Saved window layouts (perspectives)                                          | A computer. The iPad has **View > Reset Pane Sizes**.               |
| Print or save wiring views, export models as DXF                             | A computer                                                          |
| Export a model to LOR, Vixen, LSP, HLS or Minleon formats                    | A computer                                                          |
| AC toolbar                                                                   | A computer                                                          |

## In This Chapter

* [Show Folder and Settings](show-folder-and-settings.md): get your show onto the iPad, share it with a computer, and back it up
* [Sequencing on the iPad](sequencing.md): gestures, menus, timing, the inspector, import and export
* [Layout Editor on the iPad](layout-editor.md): add, move and edit models, and map a prop with the camera
* [Controllers, Testing and Playback on the iPad](controllers-and-playback.md): network controllers, testing, playback, batch render and FPP Connect
