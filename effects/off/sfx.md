# SFX

![Icon of the SFX effect](<../../.gitbook/assets/sfx-effect-icon.png>)

![SFX effect on a group of fountains in the sequencer grid](<../../.gitbook/assets/effect-sfx-grid.png>)

![Settings of the SFX effect with the pattern Wave](<../../.gitbook/assets/effect-sfx-settings.png>)

The SFX effect runs special effect machines such as fountains, flames, cold sparks, CO2 jets, smoke, snow and bubble machines. It plays one pattern across all heads of a model or of a group, for example a wave of water jets, and keeps each machine within its own limits.

{% hint style="warning" %}
This effect is marked Experimental (2026.24 and later). Its settings can still change.
{% endhint %}

You need one of the [DMX Special Effects Models](../../chapters/chapter-four-tabs/models/dmx-model/dmx-special-effects-models.md), or a group of them. The effect also works on [servos and skulls](../../chapters/chapter-four-tabs/models/dmx-model/dmx-servo-and-skull-models.md) and on [light bars](../../chapters/chapter-four-tabs/models/dmx-model/dmx-light-bar-models.md). It does nothing on pixel models and on submodels. It writes the DMX channels itself, so the render style, the transformation and the sub-buffer of the layer are ignored.

A **head** is one nozzle, one flame, one jet and so on. A model can have several.

## Safety

{% hint style="danger" %}
Flames, cold sparks and CO2 jets can hurt people and start fires, and xLights is not a safety device. Read [Safety first](../../chapters/chapter-four-tabs/models/dmx-model/dmx-special-effects-models.md#safety-first) before you connect a machine.
{% endhint %}

xLights doesn't fire flames, cold sparks and CO2 jets until you tick **Enable SFX Output (flame, spark, CO2)** in **Preferences > Output**. It is off by default. While it is off, xLights sends 0 to these machines when it outputs to lights. Fountains and the other machines are not affected. A sequence that is played by FPP is not affected either: it fires the machines whatever this setting says.

Only the SFX effect and the [DMX](dmx.md) effect can fire flames, cold sparks and CO2 jets. Other effects can do it only if you turn on **Allow Pixel Effects To Fire** in the settings of the model.

{% hint style="info" %}
**iPad:** In the Layout Editor, open **Controllers** with no controller selected. The setting is under **Global Output Settings**.
{% endhint %}

## Pattern and timing

| Option/Settings | Description |
| --- | --- |
| **Pattern** | What the heads do together (default Steady). See the list below. |
| **Level** | The highest output, in percent of what the head can do: the height of a fountain or the size of a flame (0 to 100, default 100). Has a value curve. A machine that is only on or off runs while the pattern is in its upper half. |
| **Low Level** | The output between the peaks (0 to 100, default 0). Above 0, the heads never stop completely. |
| **Cycles** | How often the pattern repeats during the effect (0.1 to 50, default 1). For Shot and Leapfrog without a timing track, it is the number of shots or runs. |
| **Waves** | Wave only: number of peaks across the heads at the same time (0.1 to 10, default 1). |
| **Direction** | Which way the pattern travels: Forward (default), Reverse, Bounce, From Center or From Edges. |
| **Overlap** | Chase and Shape only: how much the turn of one head runs into the turn of the next, in percent (0 to 95, default 0). 0 is one head at a time. |
| **Start At** | The head that a pattern starts with (1 to 512, default 1). |
| **Shot Order** | Shot only: All (default, all heads together), Alternate (odd, then even), In Turn or Random. |
| **Shot Length (ms)** | Shot and Leapfrog: length of each burst in milliseconds (50 to 5000, default 300). |
| **Hold For Mark Length** | Shot with a timing track: each shot lasts as long as its timing mark. Off by default. |
| **Land On Next Head** | Leapfrog only: each head fires so high that its water lands on the next head. On by default. |
| **Cross Lean** | Cross only: how far neighboring heads lean toward each other (0 to 100, default 50). |
| **Shape** | Shape only: the curve that each head plays. Draw it with the value curve of this setting. 0 is **Low Level** and 100 is **Level**. The curve runs over one turn, not over the whole effect. |
| **Shape Plays** | Shape only: In Turn (default) plays the curve head by head. Together plays it on all heads once per cycle. |
| **Between Turns** | Shape in turn only: what a head does while it waits: Off (default), Hold Level, Hold Colour or Hold Both. |
| **Timing Track** | Shot, Chase, Shape and Leapfrog: go to the next step at each mark of this track, instead of using **Cycles**. |

These are the patterns:

| Pattern | What it does |
| --- | --- |
| Steady | All heads hold **Level**. If **Low Level** is above 0, they swell between the two. |
| Wave | Peaks roll along the heads. |
| Chase | The heads take turns. |
| Shot | Short bursts, on the timing marks if you choose a track. |
| Leapfrog | A burst goes from head to head. Each head fires as the water of the last one lands. |
| Cross | Neighboring heads lean toward each other so that their jets cross, and pulse in turn. The heads need pan or tilt. |
| Bloom | Opens from the middle to the outside. |
| Dance | Each head moves on its own. |
| Finale | Everything builds up to full. |
| Shape | Plays a curve that you draw. |

## Follow the music

These settings need a sequence with audio.

| Option/Settings | Description |
| --- | --- |
| **Drive By Audio** | What part of the music drives the pattern. See the list below. Default Off. |
| **Audio Gain (%)** | Makes the reaction stronger or weaker (0 to 400, default 100). |
| **Audio Rise (ms)** | How long the heads take to go up with the music (0 to 2000, default 0). 0 is at once. |
| **Audio Fall (ms)** | How long the heads take to come down again (0 to 5000, default 300). A longer time keeps pumps and valves from switching all the time. |
| **Onset Sensitivity** | Onsets only: a higher value finds quieter beats too (0 to 100, default 50). |
| **Lowest Note**, **Highest Note** | The range of notes to use, as MIDI numbers (0 to 127, default 48 and 84). 60 is Middle C. Used by Note Range, Notes, Strongest Note and the lights setting Follow Pitch. |
| **Hit On Time** | Sends each command early, by the delay that is set in the model, so that the water or flame is at its peak on the beat. On by default. At the start of an effect, the bar in the grid stays empty for the length of this delay. |

| Drive By Audio | What it does |
| --- | --- |
| Level | All heads follow the loudness. |
| Low, Mid, High | All heads follow the loudness of the low, middle or high sounds. Low follows a kick drum. |
| Note Range | All heads follow the notes between **Lowest Note** and **Highest Note**. |
| Spectrum | Each head has its own part of the sound, with the low sounds at the first head. |
| Notes | The notes are spread across the heads, and a head goes up while its notes are among the strongest. |
| Strongest Note | Only the head with the strongest note goes up. |
| Onsets | Shot, Chase, Leapfrog and Shape take a step on each beat that xLights finds, if no timing track is chosen. |

## Heads and order

| Option/Settings | Description |
| --- | --- |
| **Turns By** | What takes a turn: each Head (default), all heads of a Model together, or everything in a Group Member together. |
| **Order** | The order of the heads: Group Order (default), Left To Right, Bottom To Top, Front To Back, Around or From Centre. All but Group Order use the positions in the layout. |
| **Level Heads Together** | Heads that are side by side in the chosen order take their turn together, for example a whole row of a grid. Not with Group Order. Off by default. |
| **Heads** | Which heads take part: All (default), Odd, Even, Every Nth or Range. The others are free for another layer. |
| **Every Nth** | The first head and every Nth after it (2 to 64, default 2). |
| **First Head**, **Last Head** | The range of heads. 0 for **Last Head** (default) is the last one there is. |

## Lights

These settings work for heads that have lights.

| Option/Settings | Description |
| --- | --- |
| **Lights** | <p>Per Head (default): spreads the palette across the heads.</p><p>Follow Level: goes from the first color of the palette at a low level to the last at a high level.</p><p>Flash On Hit: flashes as each jet starts.</p><p>Colour Timeline: runs through the palette during the turn of each head.</p><p>Follow Pitch: takes the color from the strongest note.</p><p>Off: leaves the lights to another layer.</p> |
| **Strobe Rate** | Flashes per second, for heads with a strobe (0 to 30, default 0). 0 is no strobe. The **Max Flash Rate** of a light bar limits it. |
| **Strobe Follows Level** | The flashes get faster with the level. Off by default. |

{% hint style="danger" %}
Rapid flashing can trigger seizures in people with photosensitive epilepsy. The usual advice for an audience is 3 flashes a second or fewer.
{% endhint %}

## Aim

These settings move heads that have pan or tilt.

| Option/Settings | Description |
| --- | --- |
| **Aim** | <p>Fixed (default): the heads stay where the model aims them.</p><p>Sweep: all heads swing together.</p><p>Fan: the heads spread open from the middle and close again.</p><p>Scissor: neighbors swing in opposite directions.</p><p>Circle: the heads lean out and turn round and back.</p> |
| **Aim Cycles** | Number of swings during the effect (0.1 to 50, default 1). |
| **Aim Range** | How much of the pan and tilt range a swing uses, in percent (0 to 100, default 50). |

## Random Patterns May Fire

Flames, cold sparks and CO2 jets don't take part in the pattern Dance and in random shots, so that nothing fires at a moment that nobody chose. Tick **Random Patterns May Fire** only if you really want that. **Create Random Effects** never uses the SFX effect.

## Example: a wave across a fountain

1. Add a Fountain model on the **Layout** tab, or a group of several.
2. In the sequencer, drop the **SFX** effect on its row.
3. Set **Pattern** to Wave, **Cycles** to 4 and **Low Level** to 20, so that the jets never stop completely.
4. Choose two or more colors in the Colors window. With **Lights** set to Per Head, they are spread across the jets.
5. Play the sequence and look at the House Preview.
6. To let the wave follow the song, set **Drive By Audio** to Level.

## Check the result

Run **Tools > Check Sequence** before you use the machines. It warns, for example, about:

* An SFX effect on a model that has no special effect heads.
* Bursts that are skipped or shortened because of the limits of the machine.
* A strobe that is faster than the light bar allows.
* The pattern Cross on heads without pan or tilt.
* A timing track that is missing or has no marks inside the effect.
* Heads that sit out because of a random pattern, and heads that need more time than there is before the first mark.
* **Drive By Audio** in a sequence without audio.
