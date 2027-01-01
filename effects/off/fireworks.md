# Fireworks

![Icon](<../../.gitbook/assets/image (1120).png>)

![Sequencer Grid](<../../.gitbook/assets/image (511).png>)

![Fireworks settings with the default values](<../../.gitbook/assets/effect-fireworks-settings.png>)

The Fireworks effect creates a fireworks type of effect of exploding lights in a burst. Used most effectively on models such as a mega tree or a matrix.

One or multiple colors can be used for the effect. Each explosion uses one of the selected colors, picked at random, so several colors give you explosions in different colors.

| Option/Settings | Description |
| --- | --- |
| **Number of Explosions** | The number of explosions, spread at random over the length of the effect (1 to 50, default 16). Not used when **Fire with music** or **Fire with timing track** is on. |
| **Particles in Explosion** | Controls the number of particles in each explosion (1 to 100, default 50). Has a value curve. |
| **Velocity of Particles** | Controls the speed of the exploding particles (1 to 10, default 2). Higher values make larger bursts. Has a value curve. |
| **X Velocity** | Left/right movement of the firework (-100 to 100, default 0). Positive values move it to the right. Has a value curve. |
| **Y Velocity** | Up/down movement of the firework (-100 to 100, default 0). Positive values move it up. Has a value curve. |
| **X Location** | Left/right location of the firework as a percentage of the width (0 to 100). -1 (default) picks a random place in the middle half of the model. Has a value curve. |
| **Y Location** | Bottom/top location of the firework as a percentage of the height (0 to 100). -1 (default) picks a random place in the middle half of the model. Has a value curve. |
| **Hold color** | When enabled (default), the particles keep the color they started with. When disabled, they follow their palette color as it changes, which you only see when that color is a color curve. |
| **Gravity** | When enabled (default), the particles fall down to the ground. When disabled, they fly in straight lines. |
| **Particle Fade** | Defines how long the particles stay visible after the initial burst (1 to 100, default 50). Higher values make them last longer. Has a value curve. |
| **Fire with music** | When enabled, the volume of the music triggers the fireworks instead of a set number of explosions. Off by default. |
| **Trigger level** | How loud the music needs to be to trigger a firework when **Fire with music** is on (0 to 100, default 50). While the music stays above this level, another firework follows about every 20 frames. |
| **Fire with timing track** | When enabled, a firework is triggered at the start and at the end of every timing mark in the selected timing track. Marks that touch give one firework where they meet. Off by default. |
| **Timing Track** | The timing track to use when **Fire with timing track** is on. Check Sequence reports an error if none is selected. |

**Fire with music** and **Fire with timing track** can be on at the same time. Both then trigger fireworks.

{% hint style="success" %}
Add multiple layers of fireworks with different colors on each layer to get more explosions with multiple colors at the same time. Set different velocities and number of explosions on each layer.
{% endhint %}
