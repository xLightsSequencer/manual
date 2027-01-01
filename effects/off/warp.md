# Warp

![Icon](<../../.gitbook/assets/image (417).png>)

![Sequencer Grid](<../../.gitbook/assets/image (1009).png>)

![Warp effect settings](<../../.gitbook/assets/effect-warp-settings.png>)

The Warp effect distorts the pixels in the layers below it. By itself it does nothing, so put it on a layer above another effect.

It needs [Canvas](../../chapters/chapter-four-sequencer/layers/layer-blending.md#canvas) in Layer Blending. xLights ticks **Canvas** when you add a new Warp effect. If the effect does nothing, check that **Canvas** is still ticked.

| Option/Settings | Description |
| --- | --- |
| **Warp Type** | The kind of distortion (default **water drops**). See the list below. |
| **Treatment** | <p><strong>constant</strong> (the default) repeats the warp during the effect.</p><p><strong>in</strong> does it once, and ends with the normal picture.</p><p><strong>out</strong> does it once, and starts with the normal picture.</p><p><strong>in</strong> and <strong>out</strong> are only for <strong>dissolve</strong>, <strong>circle reveal</strong>, <strong>banded swirl</strong>, <strong>ripple</strong>, <strong>circular swirl</strong> and <strong>drop</strong>.</p> |
| **X**, **Y** | The place on the model where the warp is centered (0 to 100, default 50). Not used by **dissolve**, **drop** and **wavy**. Both have a value curve. |
| **Cycle Count** | How many times the warp repeats during the effect (1 to 10, default 1). Only for the **constant** treatment. **water drops**, **wavy**, **sample on**, **mirror**, **copy**, **flip** and **speed** do not use it. |
| **Speed** | <p>From 0 to 40, default 20. What it does depends on the type:</p><p>For <strong>ripple</strong> and <strong>wavy</strong>, it is how fast the waves move.</p><p>For <strong>water drops</strong>, it is how close together the rings are.</p><p>For <strong>circular swirl</strong>, it is how tight the swirl is.</p> |
| **Frequency** | How close together the waves are (0 to 40, default 20). For **banded swirl** and **ripple**. |

### Warp Types

| Warp Type | What it does |
| --- | --- |
| **water drops** | Adds ripples, like drops that fall in a lake. |
| **dissolve** | Pieces of the picture disappear and reappear. |
| **circle reveal** | A growing or shrinking circle shows or hides the picture. |
| **banded swirl** | Mixes the picture, like stirring colors in water. |
| **ripple** | Bounces the picture as if it was lying on a trampoline. |
| **single water drop** | Adds the ripple of a single drop. |
| **circular swirl** | Mixes the picture in a circular pattern. |
| **drop** | The picture melts downward. |
| **wavy** | Moves the picture like a flag in the wind. |
| **sample on** | Takes one pixel of the picture and fills the whole model with its color. **X** and **Y** choose the pixel. |
| **mirror** | Mirrors the part to the left of and below the **X**, **Y** point onto the other side. |
| **copy** | Repeats the part to the left of and below the **X**, **Y** point on the other side. |
| **flip** | Replaces the part to the left of and below the **X**, **Y** point with a mirror image of the opposite side of the model. With **X** or **Y** at 100, the whole picture is flipped in that direction. |
| **speed** | Plays the layers below in slow motion. **X** changes to **Speed %**: 50 is half speed and 100 is normal speed. |

{% hint style="info" %}
**iPad:** With the **speed** type, the first slider is still called **X**. It sets the speed in percent.
{% endhint %}

{% hint style="danger" %}
This effect uses a lot of CPU resources. If it is placed on large model groups, like whole house model groups, it **WILL** increase render times significantly.
{% endhint %}
