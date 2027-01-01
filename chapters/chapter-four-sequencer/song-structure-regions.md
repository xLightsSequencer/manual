# Song Structure Regions

Song Structure Regions let you divide the sequence timeline into named, colored sections, for example *Intro*, *Verse*, *Chorus*, *Bridge* and *Outro*, and then act on each section as a whole. Once a song is broken into regions you can copy the effects from one region to another, recolor every effect in a region, and export individual regions (or all of them) as brand new sequences. Regions are drawn as a colored tint behind the timeline ruler, with the region name at the bottom of the ruler and a vertical line between regions. The grid below gets a faint tint in the same colors.

![Timeline ruler divided into named regions in different colors](<../../.gitbook/assets/sequencer-song-regions.png>)

{% hint style="info" %}
**iPad:** Regions are shown over the waveform. See [Song Structure Regions on the iPad](song-structure-regions.md#song-structure-regions-on-the-ipad).
{% endhint %}

## Creating Regions

Regions are bounded by *boundaries*. Each pair of adjacent boundaries (and the start and end of the sequence) defines a region. There are two ways to create them.

### Adding Boundaries Manually

Right click on the timeline ruler (the strip with the time scale, not the waveform) at the point where you want a section to begin, and choose **Add Song Structure Boundary Here**. You can also hold **Alt** (**Option** on a Mac) and click the ruler. Repeat at each point where a new section starts.

The first boundary makes two regions, *Region 1* and *Region 2*. Each further boundary splits the region it is in.

* To move a boundary, drag it along the ruler.
* To remove a boundary, right click exactly on it and choose **Delete Song Structure Boundary**. The two regions beside it become one. The menu item is only there when you click close to a boundary.

![Right click menu of the timeline ruler with the song structure items](<../../.gitbook/assets/sequencer-song-regions-menu.png>)

### Creating Regions from a Timing Track

If you already have a timing track that marks the sections of the song (for example a track whose marks are labeled with the section names), you can turn it into regions in one step. Right click the timing track name in the row headings area and choose **Create Song Regions from Timing Track**.

xLights creates one region for each timing mark, using the timing mark's label as the region name and assigning each a color from the palette. A mark without a label becomes *Region 1*, *Region 2* and so on. Any gaps between marks, the lead-in before the first mark and the tail after the last are filled with unnamed gray regions so the whole timeline is covered.

{% hint style="warning" %}
If song structure already exists you are asked to confirm. This replaces all your regions and all your song structure views.
{% endhint %}

{% hint style="info" %}
Only named regions are included when you export *all* regions, so the unnamed filler regions created to cover gaps are skipped during a bulk export.
{% endhint %}

## Editing a Region

Right click inside a region on the ruler and choose **Edit Region "..."** to open the region editor. Here you can give the region a name and pick one of eight colors: Blue, Green, Orange, Purple, Teal, Red, Slate or Amber. The chosen color is used for the band tint, making it easy to see the structure of the song at a glance.

![Edit region window with the name of the region and the color swatches](<../../.gitbook/assets/sequencer-song-region-edit.png>)

## Per-Region Bulk Actions

Right clicking inside a region offers actions that operate on every effect that falls within that region's time range, across all layers of all models and model groups. Effects on submodels, strands and nodes, and timing tracks, are not affected.

| Action | What it does |
|---|---|
| **Edit Region** | Rename the region and choose its color. |
| **Copy Effects to Region** | Submenu listing the other regions. Copies all effects in the current region into the chosen target region, shifting them by the difference in start times. Effects are only placed where the target is empty, so existing effects are not overwritten. |
| **Apply Selected Effect Palette to Region** | Applies the color palette of the currently selected effect to every effect in the region. This item is only enabled when an effect is selected in the grid. |
| **Export Song Region as New Sequence** | Saves just this region as a new `.xsq` sequence (see below). |

Copy and palette operations are added to the undo history, so they can be reversed with the normal undo command.

{% hint style="success" %}
**Copy Effects to Region** is ideal for repeated sections. Build the effects for your first chorus, then copy them onto every other chorus region in a couple of clicks. The effects land in the same relative position within each region.
{% endhint %}

## Filling a Region from Timing Marks

You can repeat one effect on every timing mark of a region, for example a flash on each beat of the chorus.

1. Make the timing track with the beats active.
2. Put one effect in the region and set it up as you want it.
3. Right click the effect and choose **Fill Region from Timing Marks**.

xLights places a copy at the start of each mark in the region, on the same row and with the same length. A copy that would run past the end of the region is cut off there. Places that already have an effect are skipped. The whole fill is one undo step.

## Exporting Regions as Sequences

Each region can be saved as a standalone sequence, which is useful for reusing a section or working on it in isolation.

* **Export Song Region as New Sequence**: right click inside a region and choose this option. A save dialog opens with the region name pre-filled; the region is written out as a new `.xsq` file.
* **Export All Song Regions as Sequences**: available whenever regions exist. Choose a destination folder and xLights writes each *named* region to its own `.xsq` file (unnamed filler regions are skipped). A progress dialog shows the export and can be canceled.

If the sequence has audio, the matching piece of the song is saved as an .m4a file beside each new sequence. The new sequence holds the timing tracks and the models that have effects in the region.

## Song Structure Views

You can keep more than one arrangement of regions for the same sequence using **Song Structure Views**. The **Song Structure Views** submenu is in the right click menu of the ruler once you have regions. It lets you create a **New View...**, **Duplicate Current View...**, **Rename Current View...** or **Delete Current View**, and select which view is active from the list. Each view holds its own set of regions, so you can, for example, keep one coarse view of the major sections and another, finer breakdown. The last view cannot be deleted.

## Clearing Regions

To remove all song structure from the sequence, right click on the ruler and choose **Clear Song Structure**. After you confirm, all regions and all views are removed.

{% hint style="info" %}
Song structure is saved with the sequence, so your regions and views are still there the next time you open it.
{% endhint %}

## Song Structure Regions on the iPad

To make the first regions on the iPad, touch and hold the name of a timing track and choose **Create Song Regions from Timing Track**. The regions appear as colored bands over the waveform.

Touch and hold a band to open the **Song Region** menu:

| Menu item | What it does |
|---|---|
| **Edit Region…** | Rename the region and choose its color. |
| **Copy Effects to Region…** | Copies the effects of this region to another one. |
| **Apply Selected Effect's Palette** | Gives every effect in the region the colors of the selected effect. |
| **Export Region as Sequence…**, **Export All Regions…** | Saves one or all regions as new sequences. |
| **Add Boundary Here**, **Delete Boundary** | Splits the region at this point, or removes the boundary near it. |
| Names of the views | Switches to another song structure view. |
| **New View…**, **Duplicate View**, **Rename View…**, **Delete View** | Works on the song structure views. |

Drag a boundary in the waveform to move it. **Fill Region from Timing Marks** is in the menu of an effect.
