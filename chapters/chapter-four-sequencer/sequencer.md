# Sequencer

## Sequencer

![Main tabs of xLights, Layout and Sequencer, with Sequencer selected](<../../.gitbook/assets/sequencer-tab-strip.png>)

The sequencer is where the majority of time will be spent and where most of the functionality that the user sees resides. The main areas and functions of the Sequencer tab are as follows:

![Sequencer tab with its panels, waveform, timing tracks, models and effects labeled](<../../.gitbook/assets/sequencer-overview.png>)

| Area | What it is for |
| --- | --- |
| **View** | Chooses which models and timing tracks are listed. See [Views](views.md). |
| Magnifying glass beside **View** | Shows or hides a box that filters the rows. See [Finding a row](#finding-a-row). |
| **Time** | The current position. While a range is highlighted on the waveform, its length is shown below as **Selected**. |
| Ruler | The time scale. Click or drag here to play, right-click for zoom, tags and song structure. See [Timeline and Waveform](timeline-and-waveform.md). |
| Audio waveform | The music. |
| [Timing tracks](timing-tracks.md) | Marks that divide the song. Click the circle in front of a track to make it active. |
| Models | The models and model groups of the current view, one row each, with more rows for extra [layers](layers/README.md). |
| Timeline grid | The effects. |
| **Suspend Render** | Stops xLights from rendering while you edit. See [Suspend Render](#suspend-render). |
| **Model Preview**, **House Preview** | One model, or the whole display, with the effects playing on it. |
| **Effect Settings**, **Colors**, **Layer Settings**, **Layer Blending** | The settings of the selected effect. |
| **Effects** (Effect Dropper) | The effects you can drag to the grid. The Effects toolbar has the same icons. |
| **Effect Assist** | An extra editor that some effects use. |

The windows around the grid can be moved, closed and opened again. See [Windows](windows.md).

{% hint style="info" %}
**iPad:** the sequencer is laid out differently. The toolbar is at the top, the effects are in a strip that you scroll sideways, and the inspector and previews are turned on and off with buttons in the toolbar. See [Sequencing on the iPad](../chapter-seven-ipad/sequencing.md).
{% endhint %}

### Toolbars

Point at a button to see its name. Show or hide a toolbar with **View > Toolbars**, and drag a toolbar by the dots at its left end to move it.

| Toolbar | Buttons |
| --- | --- |
| Main | **Select Show Directory**, **New Sequence**, **Open Sequence**, **Save Sequence** (saves the layout instead when the Layout tab is in front), **Save As**, **Render All** |
| Play | **Play**, **Pause**, **Stop**, **First Frame**, **Last Frame**, **Replay Section**, **Output To Lights** |
| Windows | Each button opens or closes a window: **Effect Settings**, **Colors**, **Layer Settings**, **Layer Blending**, **Model Preview**, **House Preview**, **Display Elements**, **Effect Dropper**, **Effect Assist**, **Select Effects** |
| Paste | **Paste By Time** keeps the length of the copied effects. **Paste By Cell** fits them to the timing marks. |
| View | **Zoom In**, **Zoom Out**, **Settings** (the settings of the open sequence) |
| Effects | One icon per effect. Drag an icon to the grid. |
| Tools | **Test**, **Check Sequence**, **Package Sequence**, **Batch Render**, **FPP Connect**, **Bulk Controller Upload**, **View Log** |
| AC | Tools that draw On, Off, Shimmer, Twinkle and Ramp effects for AC lights |

**Output To Lights** sends what you play to your controllers. When it is off, you only see the previews.

{% hint style="info" %}
**iPad:** the toolbar has, among others, buttons to go to the start, back 10 seconds, stop, play or pause, forward 10 seconds, replay the selected section, a slider for the position, a light bulb for output to lights and a paint palette for Render All.
{% endhint %}

### Finding a row

In a big show, click the magnifying glass beside **View**, or press **Ctrl+F** (**Cmd+F** on a Mac), and type part of a name in **Filter props...**. Only the models that match stay in the grid.

* **Enter** closes the box, shows all rows again and scrolls to the first match.
* **Esc** closes the box and goes back to where you were.

{% hint style="info" %}
**iPad:** there is no row filter.
{% endhint %}

### Suspend Render

xLights renders each change you make in the background. On a large show that can slow you down when you make many changes in a row. Tick **Suspend Render**, at the bottom left of the grid, to stop this. While it is on, the previews don't show your latest changes.

Clear the box when you are done, then click [Render All](render-all.md) to bring everything up to date.

{% hint style="info" %}
**iPad:** use **Playback > Suspend Background Render** in the menu bar, or **Shift+Cmd+R**. When you choose **Resume Background Render**, the changes you made in the meantime are rendered.
{% endhint %}

### Reordering Rows

Models and timing tracks can be reordered directly in the sequencer by dragging their row in the row header (the names column on the left) up or down to the position you want. On the iPad, touch and hold the name, then drag it.

Drag the first row of the model. The rows of its other layers, and its submodels, strands and nodes, can't be dragged on their own; they move with it.

{% hint style="warning" %}
In the **Master View** the order of the models is also the order in which they render, so dragging a row there can change how your show looks. In any other view it only changes the list. See [Render All](render-all.md#rendering-order).
{% endhint %}

### Song Structure Regions

Song Structure Regions let you divide the timeline into named, colored sections - such as Intro, Verse, Chorus and Bridge - so you can see the structure of the song at a glance. Regions can be created from an existing timing track's marks.

Each region supports bulk actions that operate on everything inside it, including copying its effects to another region and applying a color palette. You can also export one or more regions as new, self-contained sequences, which is useful for reusing a chorus or other repeated section.

{% content-ref url="song-structure-regions.md" %}
[song-structure-regions.md](song-structure-regions.md)
{% endcontent-ref %}
