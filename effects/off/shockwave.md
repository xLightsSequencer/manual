# Shockwave

![Icon](<../../.gitbook/assets/image (929).png>)

![Sequencer Grid](<../../.gitbook/assets/image (764).png>)

{% tabs %}
{% tab title="Position" %}
![Position tab of the Shockwave effect](<../../.gitbook/assets/effect-shockwave-settings.png>)
{% endtab %}

{% tab title="Options" %}
![Options tab of the Shockwave effect with a timing track selected](<../../.gitbook/assets/effect-shockwave-options.png>)
{% endtab %}
{% endtabs %}

The Shockwave effect describes a circular object that starts small and expands to a larger circle. The effect can be configured to do the opposite i.e. start as a large circle and shrink to a smaller one.

One or multiple colors can be used for the effect. If multiple colors are used, each ring changes from the first selected color to the last while it expands or contracts.

| Option/Settings | Description |
| --- | --- |
| **Position: Center X**, **Center Y** | Center of the ring (0 to 100, default 50). Both have a value curve. |
| **Position: Radius1**, **Radius2** | Size of the ring at the start and at the end (0 to 750, default 1 and 10). If Radius2 is larger than Radius1, the ring expands. If Radius2 is smaller, the ring contracts. Both have a value curve. |
| **Position: Width1**, **Width2** | Thickness of the ring at the start and at the end (0 to 255, default 5 and 10). Both have a value curve. |
| **Options: Acceleration** | Changes the speed on the way (-10 to 10, default 0). Positive values start slowly and speed up. Negative values start fast and slow down. |
| **Options: Cycles** | Number of rings during the effect (1 to 100, default 1). With a timing track, this many rings start at each mark. |
| **Options: Blend Edges** | If selected, the edges of the ring are soft. If not selected, they are sharp. On by default. |
| **Options: Scale to Buffer** | If selected, the ring fits models of any size: with a radius of 100, it is as wide as the longer side of the model. If not selected, the radius and the width are numbers of pixels. On by default. |
| **Options: Timing Track** | A timing track can be selected to trigger the shockwave. When set, a new shockwave is started at each mark in the chosen timing track instead of running over the whole effect. |
| **Options: Filter** | Uses only the marks whose label contains this word. Leave it empty to use all marks. |
| **Options: Regex** | Treats the filter as a regular expression, which can match any part of the label. |
| **Options: Duration (ms)** | How long each ring lasts after its mark, in milliseconds (50 to 5000, default 1000). Only with a timing track. |
