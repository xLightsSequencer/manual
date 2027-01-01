# Liquid

## Liquid

![Icon](<../../.gitbook/assets/image (4) (1) (1).png>)

![Sequencer Grid](<../../.gitbook/assets/image (1092).png>)

![Liquid settings with the default values and the Top source tab open](<../../.gitbook/assets/effect-liquid-settings.png>)

The Liquid effect is based on a liquid particle simulation algorithm. Up to four liquid particle sources can be enabled. Based on Google's LiquidFun fluid simulation. [http://google.github.io/liquidfun/](http://google.github.io/liquidfun/)

The simulation is frame-rate independent, so a sequence rendered at a different frame rate produces visually the same result. Particle flow is measured in particles per second rather than per frame.

These settings apply to the whole effect:

| Option/Settings | Description |
| --- | --- |
| **Top, Bottom, Left, Right Barrier** | Puts a wall on that edge of the model, so the particles cannot leave there. Only **Bottom Barrier** is on by default. |
| **Hold Particle Color** | When enabled (default), each particle keeps the color it was created with. When this and **Mix Colors** are both off, all particles are drawn in the first color of the palette. |
| **Mix Colors** | When enabled, particles that touch each other blend their colors. Off by default. |
| **Type** | How the particles behave: **Powder**, **Elastic** (default), **Spring**, **Tensile**, **Viscous**, **Static Pressure**, **Water**, **Reactive** or **Repulsive**. For example, Water flows freely, Elastic particles bounce, Viscous particles stick together and Powder behaves like sand. |
| **Lifetime** | How long a particle lives before it disappears, in hundredths of a second (0 to 1000). The default of 1000 is about 10 seconds. At 0 the particles live until the end of the effect. Has a value curve. |
| **Size** | Size of the particles, in thousandths of a pixel (1 to 10000, default 500). Values above 1000 can make rendering much slower. |
| **Warm Up Time** | Runs the simulation for a while before the first frame, so the effect begins with particles already in place (0 to 2500, default 0). The unit is a hundredth of a second, so 100 is 1 second. 0 starts with an empty model. |
| **Despeckle Threshold** | Fills in black pixels inside the liquid with the average color of the pixels around them (0 to 4, default 0, which is off). 1 only fills pixels without any black pixel around them; higher values also fill pixels that have a few. |
| **Gravity** | Strength of the gravity (-100.0 to 100.0, default 10.0). Negative values push the particles the other way. Has a value curve. |
| **Gravity Angle** | Direction in which gravity pulls, in degrees (0 to 360, default 0): 0 is down, 90 is left, 180 is up and 270 is right. Has a value curve. |

### Particle sources

There is a tab for each of the four sources: **Top**, **Lef** (left), **Bot** (bottom) and **Rig** (right). Each starts at the middle of its edge and points inward, but you can place it anywhere. Every enabled source uses the next color of the palette.

| Option/Settings | Description |
| --- | --- |
| **Enabled** | Turns this source on. Only the **Top** source is on by default. The other settings on the tab are grayed out until the source is enabled. |
| **X** | Left/right position of the source, as a percentage of the width (0 to 100). Has a value curve. |
| **Y** | Bottom/top position of the source, as a percentage of the height (0 to 100). Has a value curve. |
| **Direction** | The direction in which the particles leave the source, in degrees (0 to 360): 0 is right, 90 is up, 180 is left and 270 is down. Has a value curve. |
| **Velocity** | The speed at which the particles leave the source (0 to 1000, default 100). Has a value curve. |
| **Flow** | How many particles the source releases (0 to 1000, default 100). The slider is non-linear, giving finer control at low values: 100 is 400 particles per second, 500 is 2000 and 1000 is 20000. Has a value curve. |
| **Source Size** | Width of the source (0 to 100, default 0). At 0 the particles come from a single point. Has a value curve. |
| **Flow Matches Music** | When enabled, the flow follows the volume of the music: more particles in loud parts, fewer in quiet parts. Off by default. |

{% hint style="info" %}
The effect draws at most as many particles as the model has pixels, up to 100000 (a model with fewer than 100 pixels can have 100). When the limit is reached, the oldest particles are removed. Check Sequence warns you when the settings ask for more than 100000.
{% endhint %}
