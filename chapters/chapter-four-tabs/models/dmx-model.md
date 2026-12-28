# DMX Model

### **DMX model**

![DMX models in the preview: General, Floodlight, Area Flood, LED Bar, Fountain, Flame, two moving heads and a skull](<../../../.gitbook/assets/layout-dmx-model-types.png>)

DMX models describe fixtures that are controlled by the value of each channel, such as floodlights, moving heads, light bars, servos and special effects machines. There are many types, and each one is drawn differently in the preview and has its own settings.

1. On the **Layout** tab, click the **DMX** button in the row of model buttons. A menu with the DMX types opens.
2. Choose a type.
3. Hold the mouse button and drag in the preview to draw the model.

{% hint style="info" %}
**iPad:**

1. Choose **Tools > Edit Layout...** and tap the button that adds a model. The **Add Model** list opens.
2. Choose a type. The names start with "DMX", for example **DMX Moving Head**. Area Flood is called **DMX Flood Area**.
3. Tap the canvas to place the model.
{% endhint %}

![The menu of the DMX button with all DMX model types](<../../../.gitbook/assets/layout-dmx-add-menu.png>)

These are the types:

| Type | Use it for | More |
| --- | --- | --- |
| General | Any fixture that has no type of its own | [General](#general) |
| Floodlight, Area Flood | Color floodlights | [Floodlight/ Area Flood](#floodlight-area-flood) |
| LED Bar, Blinder, Strobe Bar, Moving Bar | Fixtures with a row or grid of cells | [DMX Light Bar Models](dmx-model/dmx-light-bar-models.md) |
| Fountain, Cold Spark, Flame, CO2 Jet, Smoke Machine, Snow Machine, Bubble Machine | Special effects machines | [DMX Special Effects Models](dmx-model/dmx-special-effects-models.md) |
| Moving Head Adv | Moving heads, drawn with a 3D body | [DMX Moving Head Advance](dmx-model/dmx-moving-head-advance.md) |
| Moving Head | Moving heads, drawn in a simple style | [Moving Head](#moving-head-moving-head-3d) |
| Servo, Servo 3D | Animated props moved by servos or air cylinders | [DMX Servo and Skull Models](dmx-model/dmx-servo-and-skull-models.md) |
| Skull | Talking skulls | [DMX Servo and Skull Models](dmx-model/dmx-servo-and-skull-models.md) |

**Servo 3D** is in the menu only while the preview is in 3D. On the iPad it is always in the list.

{% hint style="info" %}
A new model has example channel numbers. They almost never match your fixture. Look up the channel list of the mode your fixture is set to in its manual, then set **# Channels** and every channel property to match. A channel set to 0 is not used.
{% endhint %}

{% hint style="info" %}
**iPad:** The DMX types and settings are the same, but the iPad sends only to network controllers. It has no USB or serial DMX output. Use an Art-Net or sACN (E1.31) controller to reach DMX fixtures.
{% endhint %}

### Import a fixture from a GDTF file

Many manufacturers publish their fixtures as GDTF files. xLights can build the model from such a file, with its channels, color wheels, gobos and prism.

1. On the **Layout** tab, click the **Import Custom** button and draw a box in the preview.
2. In the file window, set the file type to **General Device Type Format (\*.gdtf)** and open the file.
3. If the fixture has more than one mode, choose the mode that the fixture is set to.

{% hint style="info" %}
**iPad:**

1. In the Layout Editor, tap the import button (an arrow pointing down into two squares, just below the plus button) and choose the .gdtf file.
2. If the fixture has more than one mode, choose it in **Select DMX Mode**.
3. Tap the canvas to place the model.
{% endhint %}

Compare the result with the fixture's manual before you use it in a show.

### General

![A General DMX model in the preview](<../../../.gitbook/assets/image (19).png>)

Used to define any generic DMX fixture, such as an RGB or RGBW light with 3 or 4 channels, or a device that has no type of its own. Smoke, snow and bubble machines, flames, cold sparks and CO2 jets have [their own types](dmx-model/dmx-special-effects-models.md).

{% hint style="danger" %}
Do not set up a flame, cold spark or CO2 machine as a General model. The **Enable SFX Output** safety setting covers only models of the types Flame, Cold Spark and CO2 Jet.
{% endhint %}

### Floodlight/ Area Flood

![Floodlights in the preview](<../../../.gitbook/assets/image (10).png>)

Used for floodlights with several channels. A **Floodlight** is drawn as a round glow and an **Area Flood** as a square one. Both start with 3 channels and have the color, shutter and beam settings described below. The Single Line model can also be used for DMX floodlights.

### Moving Head/ Moving Head 3D

![A Moving Head in the Moving Head Side style next to a Moving Head Adv](<../../../.gitbook/assets/layout-dmx-moving-heads.png>)

For DMX moving heads. There are two types:

* **Moving Head** is drawn in one of six simple styles, set with **DMX Style**. **Moving Head 3D** is one of these styles.
* **Moving Head Adv** is drawn with a 3D body that you can change, and it can have Position Zones. See [DMX Moving Head Advance](dmx-model/dmx-moving-head-advance.md).

Both support pan and tilt motors, color channels, color wheels, shutter, zoom, iris, focus, frost, gobo wheels and a prism. Use the [Moving Head effect](../../../effects/off/moving-head.md) to aim them and to control the beam.

### Servo

Individual servo control, with 8 or 16 bit servos and air cylinders. See [DMX Servo and Skull Models](dmx-model/dmx-servo-and-skull-models.md).

### Skull

For skulls with servos embedded in them. Skulltronix skulls are also supported. See [DMX Servo and Skull Models](dmx-model/dmx-servo-and-skull-models.md).

![A Skull model in the preview](<../../../.gitbook/assets/image (38).png>)

### Moving Head properties

![The properties of a Moving Head model with PanMotor and Color Properties open](<../../../.gitbook/assets/layout-dmx-moving-head-properties.png>)

The other DMX types have a selection of the same properties.

| Property | Description |
| --- | --- |
| DMX Style | How the model is drawn: Moving Head Top (default), Moving Head Side, Moving Head Bars, Moving Head Top Bars, Moving Head Side Bars or Moving Head 3D. |
| Fixture | The place of this head in the row, MH1 to MH8. The Moving Head effect uses it to know which head is which. |
| # Channels | How many channels the fixture uses (1 to 512, default 8). |
| Number of Fixed Channels | Channels that are held at a value you set. See [Fixed channels](#fixed-channels). |
| Hide Body | Draws only the beam. |
| PanMotor | Channels, limits and orientation of the pan motor. See [Pan and tilt motors](#pan-and-tilt-motors). |
| TiltMotor | The same for the tilt motor. |
| Color Properties | The color system of the fixture. See [Color](#color). |
| Dimmer Properties | **Dimmer Channel**: the channel of the master dimmer (0 to 512, 0 = none). |
| Shutter Properties | The shutter and strobe channel. See [Shutter](#shutter). |
| Beam Properties | **Beam Display Length** (0 to 100, default 4) and **Beam Display Width** (0.01 to 150, default 30). They change only the preview. |
| Zoom, Iris, Focus & Frost | See [Zoom, iris, focus and frost](#zoom-iris-focus-and-frost). |
| Gobo Wheels | See [Gobo Support](#gobo-support). |
| Prism | See [Prism](#prism). |

### Fixed channels

Many fixtures have channels that must stay at one value, such as a mode or a master dimmer. **Number of Fixed Channels** was called Number of Presets in older versions.

Set the number of channels you need, then set these for each one:

| Property | Description |
| --- | --- |
| Fixed Channel N DMX Channel | The channel of the fixture. |
| Fixed Channel N DMX Value | The value to hold (0 to 255). |
| Fixed Channel N Description | A note for yourself. |

The values are written when an effect other than the DMX effect is rendered on the model. The DMX effect sets every channel itself.

{% hint style="info" %}
**iPad:** These are in the **Presets** row, which opens a list with the channel, value and description.
{% endhint %}

### Pan and tilt motors

Click the arrow in front of **PanMotor** or **TiltMotor** to see its settings.

| Property | Description |
| --- | --- |
| Channel (Coarse) | The main pan or tilt channel (0 to 512). |
| Channel (Fine) | The fine channel of a 16 bit head (0 to 512). 0 = not used. |
| Min Limit (deg) | The furthest the head may turn one way (-180 to 0, default -180). |
| Max Limit (deg) | The furthest the head may turn the other way (0 to 180, default 180). |
| Range of Motion (deg) | How far the head turns when the channel goes from 0 to 255 (default 540 for pan, 180 for tilt). |
| Orient to Zero (deg) | Turns the drawing so that it matches the real head at channel value 0 (0 to 360). |
| Orient Forward (deg) (pan) or Orient Up (deg) (tilt) | The angle from the zero position to facing forward or pointing up (0 to 360, default 90). |
| Slew Limit (deg/sec) | How fast the real head can turn, so that the preview moves as slowly (0 to 500, default 180). |
| Speed Channel | The fixture's pan/tilt speed channel, if it has one (0 to 512). In the preview it scales the Slew Limit. 0 = always full speed. |
| Reverse Rotation | Tick it if the head moves the other way than in the preview. |
| Upside Down | Tick it if the head hangs upside down. |

### Color

**Color Type** sets which of these properties are shown.

| Color Type | Properties |
| --- | --- |
| RGBW | **Red Channel**, **Green Channel**, **Blue Channel** and **White Channel**. Set White Channel to 0 if the fixture has no white. |
| ColorWheel | **Color Wheel Channel** and the colors on the wheel. See below. |
| CMYW | **Cyan Channel**, **Magenta Channel**, **Yellow Channel** and **White Channel**, for fixtures that mix color with filters. |
| Unused | The fixture has no color channels. |

A color wheel has these properties:

| Property | Description |
| --- | --- |
| Color Wheel Channel | The channel that turns the wheel. |
| Dimmer Channel | Optional. Turns the dimmer on when a color of the wheel is selected. Set it to 0 if you set the dimmer yourself. |
| Color Wheel Delay(ms) | The time the wheel needs to turn from one color to the next (0 to 10000). The Moving Head effect keeps the light dark for that time, so the colors in between are not seen. 0 = no delay. |
| Color Wheel Size | The number of colors on the wheel. Each has a **Color N** and a **Color N DMX** value (0 to 255). |
| Split Colors | Tick it if the fixture shows two colors at once for a value between two slots. |
| Scroll Ranges | The values at which the wheel turns continuously. Each range has **DMX Min**, **DMX Max** and the speed at both ends in rpm (-300 to 300, negative = backwards). |

{% hint style="info" %}
**iPad:** The rows are called **Wheel Channel**, **Wheel Delay (ms)** (0 to 5000) and **Wheel Colours**. Tap the pencil next to **Wheel Colours** to edit the colors.
{% endhint %}

### Shutter

| Property | Description |
| --- | --- |
| Shutter Channel | The shutter or strobe channel (0 to 512, 0 = none). |
| Shutter Open Threshold | The value at which the light is visible in the preview (-255 to 255). A positive number means open at that value or above. A negative number means open at that value or below: -10 is open from 0 to 10. |
| Shutter On Value | The value that opens the shutter for effects that don't set it themselves (0 to 255). With 0, xLights uses the **DMX Min** of the first **Open** range. If there is no such range, it doesn't open the shutter. |
| Shutter Ranges | A list of what the shutter does at which values (0 to 16 ranges). When there are ranges, they replace the threshold. |

Each range has a type (**Closed**, **Open**, **Strobe**, **Pulse**, **Ramp Up**, **Ramp Down** or **Random**), **DMX Min** and **DMX Max**. All types except Closed and Open also have the flash rate at both ends in Hz (0 to 100). With ranges, the preview shows the strobe and you can set a strobe rate in the Moving Head effect.

### Zoom, iris, focus and frost

Set **Zoom Channel**, **Iris Channel**, **Focus Channel** and **Frost Channel** if the fixture has them (0 to 512, 0 = none). Once a channel is set, more rows appear: a fine channel, **DMX Min** and **DMX Max**, and what the fixture does at those two values.

| Feature | Extra settings |
| --- | --- |
| Zoom | The beam angle in degrees at DMX Min and at DMX Max (0 to 170) |
| Iris | How far open the iris is at DMX Min and at DMX Max, in percent |
| Focus | Where in its travel the picture is sharp, in percent |
| Frost | How strong the frost is at DMX Min and at DMX Max, in percent |

The preview then shows the real beam angle, and you can set these features by percentage in the Moving Head effect.

### Gobo Support

A moving head model can have one or two gobo wheels. Set **Gobo Wheel 1 Channel** and, for a second wheel, **Gobo Wheel 2 Channel**. Once a channel is set, these settings appear for that wheel:

| Property | Description |
| --- | --- |
| Slots | The number of gobos on the wheel (up to 32). Each slot has a name, an **Image**, a **File**, and the **DMX Min** and **DMX Max** values that select it. |
| Shake Ranges | The values at which the fixture shakes a gobo: the slot, DMX Min and DMX Max, and the rate at both ends in Hz (0 to 50). |
| Rotation Channel | The channel that turns the gobo (0 = none). |
| Rotation Fine Channel | The fine channel for the rotation (0 = none). |
| Rotation Ranges | What the rotation channel does at which values: **Index** (a fixed angle), **Spin** (a speed in rpm, negative = counter-clockwise) or **Stop**. |

For **Image**, choose one of the built-in pictures (Open, Dots, Star, Breakup, Spiral, Lines, Triangle, Ring, Flower, Bubbles, Vortex, Rays, Tunnel, Cross, Trefoil, Water, Wave, Flames or Reducer). To use your own picture, choose a png, bmp, jpg, gif or svg file in the **File** row of the slot (a webp file can be chosen, but it doesn't work). **Image** then shows **Image File**. The bright parts of the picture let the light through. A file from outside the show and media folders is copied to the **gobos** folder in the show folder.

Once the model is set up, the **Beam** page of the [Moving Head effect](../../../effects/off/moving-head.md) lets you pick a gobo by name and set its rotation and shake, so you do not have to remember the DMX values.

![The Gobo Wheels properties of a moving head with the slots of wheel 1 open](<../../../.gitbook/assets/layout-dmx-gobo-wheels.png>)

### Prism

Set **Prism Channel** if the fixture has a prism. Each slot (up to 16) has a name, the number of **Facets** (0 = no prism in the beam), **Linear** (the copies of the beam are in a row, not in a ring), **DMX Min** and **DMX Max**. A rotation channel, a rotation fine channel and rotation ranges work the same way as for a gobo.

### Effects on DMX models

* The [DMX effect](../../../effects/off/dmx.md) sets the value of each channel directly.
* The [Moving Head effect](../../../effects/off/moving-head.md) aims moving heads and controls the beam.
* The [Servo effect](../../../effects/off/servo.md) moves servos and cylinders.
* Color effects such as On or Color Wash set the color channels.

Light bars, special effects machines and servos have render styles of their own that let you use normal effects on them. They are described on their own pages. The render style is set in [Layer Settings](../../chapter-four-sequencer/layers/layer-settings.md).

{% hint style="info" %}
Because DMX models have their own render styles, it is best to use the **Per Model Default** render style when you add effects to a group of DMX models.
{% endhint %}

### Mount other models on a moving part

Any model can follow a moving part of a servo, skull or Moving Bar model in the preview. Set **Motion Parent** and **Motion Part** in its model properties. See [Motion Parent and Motion Part](dmx-model/dmx-servo-and-skull-models.md#motion-parent-and-motion-part).
