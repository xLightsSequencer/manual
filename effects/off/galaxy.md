# Galaxy

![Icon](<../../.gitbook/assets/image (194).png>)

![Sequencer Grid](<../../.gitbook/assets/image (603).png>)

{% tabs %}
{% tab title="Start" %}
![Galaxy settings, Start tab](<../../.gitbook/assets/effect-galaxy-start.png>)
{% endtab %}

{% tab title="End" %}
![Galaxy settings, End tab](<../../.gitbook/assets/effect-galaxy-end.png>)
{% endtab %}

{% tab title="Options" %}
![Galaxy settings, Options tab, with Blend Edges and Scale To Buffer ticked](<../../.gitbook/assets/effect-galaxy-options.png>)
{% endtab %}
{% endtabs %}

The Galaxy effect draws a spiral arm that winds around a center point, from an inner radius (Start) to an outer radius (End), either clockwise or counterclockwise. Used most effectively on models such as a mega tree or a matrix.

One or multiple colors can be used for the effect. If multiple colors are selected, then the spiral will be made up of the selected colors.

| Options/Settings | Description |
| --- | --- |
| **Start: Center X, Center Y** | The center (i.e. focus) point of the galaxy, as a percentage of the width and the height of the model (0 to 100, default 50). Both have a value curve. |
| **Start: Radius** | The inner radius, where the spiral starts (0 to 250, default 1). Has a value curve. |
| **Start: Width** | The width of the arm at the inner end (0 to 255, default 5). Has a value curve. |
| **Start: Angle** | The angle in degrees at which the arm starts (0 to 360, default 0). Has a value curve. |
| **End: Radius** | The outer radius, where the spiral ends (0 to 250, default 10). Has a value curve. |
| **End: Width** | The width of the arm at the outer end (0 to 255, default 5). Has a value curve. |
| **End: Rev's** | The number of full turns the arm makes around the center (0.00 to 10.00, default 4.00). At 0 nothing is drawn. Has a value curve. |
| **Options: Head Duration** | The percentage of the effect time that the head of the spiral is moving through the model (0 to 100, default 20). The rest of the time is used by the tail, so a low value gives a long tail and a high value a short one. Has a value curve. |
| **Options: Acceleration** | Changes the speed during the effect (-10 to 10, default 0). Positive values speed up toward the end, negative values slow down. Has a value curve. |
| **Options: Reverse** | Reverses the direction of the rotation of the galaxy effect. Off by default. |
| **Options: Blend Edges** | When enabled (default), the soft edges of the arm blend into the turns of the spiral that are already drawn. When disabled, the edges fade to black and cover the turns below them. |
| **Options: Inward** | If the turns of the spiral overlap, this determines if the spiral appears to be moving inward or outward. If there is no overlap, this setting will have no effect. Off by default. |
| **Options: Scale To Buffer** | When enabled (default), the radius and width values are percentages of the larger side of the model, so a radius of 100 reaches from the center of the model to its edge. When disabled, they are pixels. Galaxy effects from sequences saved before 2025.04 keep using pixels. |
