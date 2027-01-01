# Fan

![Icon](<../../.gitbook/assets/image (81).png>)

![Sequencer Grid](<../../.gitbook/assets/image (1116).png>)

{% tabs %}
{% tab title="Position" %}

![Position tab of the Fan effect](<../../.gitbook/assets/effect-fan-position.png>)

{% endtab %}

{% tab title="Blades" %}

![Blades tab of the Fan effect](<../../.gitbook/assets/effect-fan-blades.png>)

{% endtab %}

{% tab title="Options" %}

![Options tab of the Fan effect](<../../.gitbook/assets/effect-fan-options.png>)

{% endtab %}

{% endtabs %}

The Fan effect creates spiraling blade like objects that turn around a center point, either clockwise or counterclockwise. Used most effectively on models such as a mega tree or a matrix.

One or many colors can be used for the effect. If multiple colors are selected, then each blade of the fan will be made up of the selected colors.

All sliders have a value curve.

| Option/Settings | Description |
| --------------- | ----------- |
| **Position: Center X**, **Center Y** | The center point of the fan, in percent of the model (0 to 100, default 50). |
| **Position: Radius1** | The inner radius, where the blades begin (0 to 2500, default 1). |
| **Position: Angle** | The angle the whole fan starts at (0 to 360, default 0). |
| **Position: Radius2** | The outer radius, where the blades end (0 to 2500, default 50). |
| **Position: Rev's** | Number of full turns during the effect (0 to 10.0, default 2.0). |
| **Blades: # Blades** | Number of blades (1 to 16, default 3). |
| **Blades: Width** | How much of the space each blade fills, in percent (5 to 100, default 50). |
| **Blades: Angle** | How far each blade is bent into a spiral (-360 to 360, default 90). At 0 the blades are straight. |
| **Blades: # Elements** | How many strips each color of a blade is divided into (1 to 4, default 1). |
| **Blades: Width** (below **# Elements**) | The width of each strip, in percent (5 to 100, default 100). Lower values leave gaps between the strips. |
| **Options: Duration** | How much of the effect the fan is at full size, in percent (0 to 100, default 80). The rest of the time the blades grow at the start and disappear at the end. |
| **Options: Acceleration** | A positive value starts slowly and speeds up, a negative value starts fast and slows down (-10 to 10, default 0). |
| **Options: Reverse** | Reverses the direction of the rotation of the fan effect. |
| **Options: Blend Edges** | The edges of each strip fade out (default on). When off, the edges are hard. |
| **Options: Scale to Buffer** | The two radius values are a percentage of the model size, so the fan looks the same on models of any size (default on). When off, they are pixels. It is off in sequences made before this option existed. |

{% hint style="success" %}
Playing with the radius values i.e. making radius 2 less than radius 1 can provide some interesting effects.
{% endhint %}

{% hint style="success" %}
You can create four Fan effects that each take up about one quadrant of your model (matrix/house) and have them all doing different things with their arms blending at the edges. The four positions would be x25:y25, x25:y75, x75:y75, x75:y25.
{% endhint %}
