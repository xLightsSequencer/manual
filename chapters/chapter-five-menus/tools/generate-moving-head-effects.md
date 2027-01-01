# Generate Moving Head Effects

Generate Moving Head Effects fills your moving heads with white beams that follow the song. It is a quick first version that you then change to your taste.

{% hint style="info" %}
**iPad:** this tool is not in the iPad app. Use xLights on a Windows, Mac or Linux computer. You can edit the effects it made on the iPad.
{% endhint %}

![The Generate Moving Head Effects window](<../../../.gitbook/assets/generate-moving-head-dialog.png>)

## What it adds and what you need first

The tool adds Moving Head effects that sweep when a section starts, flash in the chorus and close the song with an outro.

{% hint style="warning" %}
All the effects on the moving heads that you tick are removed first, on every layer. Lock an effect to keep it.
{% endhint %}

Before you start you need:

* An open sequence. The menu item asks for one.
* Models of the type Moving Head or Moving Head Adv. They must be in the sequence: if one is not, add it in **Display Elements**. See [DMX Model](../../chapter-four-tabs/models/dmx-model.md).
* A fixture number from 1 to 8 on each of these models. Heads with another number are skipped.
* A timing track with one mark for each bar.
* A timing track with labeled sections, if you want the chorus treated differently from the verse.

The bar and section tracks can be made from the music with the **QM Bar and Beat Tracker** (its **Bars** output) and the **QM Segmenter**. See [Timing Tracks](../../chapter-four-sequencer/timing-tracks.md).

## Choosing Bars, Sections and heads

Select **Tools > Generate Moving Head Effects**.

1. In **Bars**, choose the track with one mark per bar. A track with "bar" in its name is chosen for you. If the marks are on average less than a second apart, xLights warns when you generate that this looks like a beats track.
2. In **Sections**, choose the track with the labeled sections, or leave it at **(none)**. Without one, every bar is treated as verse.
3. For each section label, tick **Chorus** if it is a chorus. Tick **Peak** as well for the loudest choruses, which then get a burst of flashes. **Peak** does nothing in a section that is not ticked as **Chorus**. Labels with "chorus" or "hook" are ticked as chorus for you. The **QM Segmenter** gives similar parts the same number, so listen to the song to find the number of the chorus.
4. In **Moving Heads**, tick the heads to use. All are ticked at first. They are listed from left to right as they stand in your layout.

When **Generate** is gray, the window shows the reason.

## The settings

| Option | Description |
| --- | --- |
| **Chorus flash pattern** | **Alternate odd / even heads** (default), or **Left half, then right half**. |
| **Chorus flash rhythm** | How often the heads flash: **Every beat (busy)**, **Every 2 beats** (default) or **Every bar (sparse)**. |
| **Peak burst every (bars)** | In a section ticked as both **Chorus** and **Peak**, all the heads flash on the bar after the section starts, and then again after this many bars (1 to 32, default 4). |
| **Move time (ms)** | Dark time before each beam, so that the head can move without showing it (0 to 5000, default 1000). |
| **Work out the move time from each head's tilt slew limit** | Uses the speed set in each model instead of one time for all (default on). Heads without a slew limit use **Move time (ms)**. |

If you see beams sweep into place when they should appear already in position, the head needs more time. Raise **Move time (ms)**. For a head that has a slew limit, also untick **Work out the move time from each head's tilt slew limit**, or correct the limit in the model.

xLights remembers these settings for next time.

## Generate, check and undo

Click **Generate**. xLights says how many effects it added, and lists the heads that it skipped.

Render the sequence and watch it in the house preview.

![Generated Moving Head effects on four heads in the sequencer](<../../../.gitbook/assets/generate-moving-head-result.png>)

To take it all back, use **Edit > Undo** once. This also brings back the effects that were removed. You can then change the settings and generate again.

## Editing the result with the Moving Head effect

The new effects are normal Moving Head effects on the first layer of each head. Click one to change its position, color or dimmer, or delete the ones you do not want. See [Moving Head](../../../effects/off/moving-head.md).

{% hint style="info" %}
Lock the effects that you have changed by hand. If you run the tool again, locked effects stay and only the others are replaced.
{% endhint %}
