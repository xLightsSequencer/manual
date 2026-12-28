# Single Strand

![Icon](<../../.gitbook/assets/image (937).png>)

![Sequencer Grid](<../../.gitbook/assets/image (789).png>)

{% tabs %}
{% tab title="Chase" %}
![Chase tab of the Single Strand effect](<../../.gitbook/assets/effect-single-strand-chase.png>)
{% endtab %}

{% tab title="Skips" %}
![Skips tab of the Single Strand effect](<../../.gitbook/assets/effect-single-strand-skips.png>)
{% endtab %}

{% tab title="FX" %}
![FX tab of the Single Strand effect](<../../.gitbook/assets/effect-single-strand-fx.png>)
{% endtab %}
{% endtabs %}

The Single Strand effect is an effect that is used to implement chases and other such staggered effects on models that are single dimensional in nature such as house outlines, arches as well as AC models.

The effect has three tabs: **Chase**, **Skips** and **FX**. The tab that is open is the one that is used. The settings on the other two tabs have no effect.

## Chase

One or more groups of lights run along the strand.

| Option/Settings | Description |
| --- | --- |
| **Colors** | Palette (default) uses the colors that are selected in the Colors window. Rainbow uses all colors of the rainbow. |
| **Number Chases** | <p>Number of chases on the strand at the same time (1 to 20, default 1).</p><p>Has a value curve.</p> |
| **Chase Size** | <p>Length of each chase, in percent of the length of the model (1 to 100, default 10). With many long chases, there is no room left between them.</p><p>Has a value curve.</p> |
| **Cycles** | <p>How often the chase runs along the strand during the effect (0.1 to 50, default 1).</p><p>Has a value curve.</p> |
| **Timing Track** | An optional timing track that drives the chase. The chase then runs the number of **Cycles** between each two marks instead of over the whole effect. Nothing shows before the first mark and after the last one. |
| **Offset** | <p>Moves the chase along the strand, in percent of its length (-500 to 500, default 0). Use it to stagger the chase on several models.</p><p>Has a value curve.</p> |
| **Chase Types** | <p>Direction and type of the chase: Left-Right (default), Right-Left, Bounce from Left, Bounce from Right, Dual Chase, From Middle, To Middle, Bounce to Middle, Bounce from Middle.</p><p>The Static types show the chase without moving it: Static Left-Right, Static Right-Left, Static Dual, Static From Middle, Static To Middle, Static Double-Ended. They don't use Cycles and Timing Track. Use a value curve on Offset to move them.</p> |
| **Fade** | <p>None (default): the whole chase is bright.</p><p>From Head: brightest at the front, and fading toward the back.</p><p>From Tail: brightest at the back, and fading toward the front.</p><p>Head and Tail: brightest at both ends.</p><p>Middle: brightest in the middle.</p> |
| **Group All Strands** | Treats all strands of the model as one long strand, for example all arches of an Arches model. |

## Skips

Bands of light with gaps between them. Each band takes the next color of the palette.

| Option/Settings | Description |
| --- | --- |
| **Band size** | Number of lights in a row that are on (1 to 20, default 1). |
| **Skip size** | <p>Number of lights in a row that are off (0 to 20, default 1).</p><p>Examples:</p><p>A Band size of 1 and Skip size of zero will have the entire strand on.</p><p>A Band size of 1 and Skip size of 1 will have every other light on.</p><p>A Band size of 2 and Skip size of 1 will have two lights on, then one light off.</p> |
| **Starting Position** | The light at which the first band starts (1 to 20, default 1). |
| **Number of Advances** | How many times the bands move along the strand during the effect (0 to 100, default 0). Each move is as long as the **Band size**. With zero they stand still. |
| **Direction** | Left (default), Right, From Middle or To Middle. |

## FX

Animations in the style of the WLED controller software.

| Option/Settings | Description |
| --- | --- |
| **FX** | The animation (default Blink). The list is in alphabetical order. |
| **Palette** | The colors that the animation uses (default Default). |
| **Intensity** | <p>What it does depends on the animation: it can be the brightness, the size or the number of lights (0 to 255, default 128).</p><p>Has a value curve.</p> |
| **Speed** | <p>Speed of the animation (0 to 255, default 128).</p><p>Has a value curve.</p> |
