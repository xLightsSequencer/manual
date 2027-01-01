# DMX Moving Head Advance

**Moving Head Adv** is a moving head model with a 3D body. It has separate settings for the pan and tilt motors, so the preview can match the real head closely. To add one, click the **DMX** button on the **Layout** tab and choose **Moving Head Adv**. On the iPad it is **DMX Moving Head Adv** in the **Add Model** list of the Layout Editor.

Most properties are the same as those of the simple moving head and are described in [DMX Model](../dmx-model.md#moving-head-properties). This page covers the setup and the properties that are different. There is no **DMX Style** or **Hide Body**.

## Model Setup

There are two positions to set up:

* The **Zero** position is where the head points when pan and tilt are both 0. This is usually its position after it starts up.
* The **Home** position is the head pointing up and facing forward. All positions in the Moving Head effect are relative to Home.

Set them in this order:

1. Set **# Channels** and every channel of the fixture from its manual. A new model has example channel numbers.
2. Set **Range of Motion** for pan and tilt from the fixture's manual.
3. Send 0 to the pan and tilt channels of the real head, for example with **Tools > Test** (**Tools > Test Lights...** on the iPad). Then look at the model on the **Layout** tab and change **Orient to Zero** for pan and tilt until the drawing points the same way as the real head.
4. Create a blank sequence and drop a [Moving Head effect](../../../../effects/off/moving-head.md) on the head. Click the center of the position grid, so that Pan 0 and Tilt 0 are set for the head.
5. If the head does not point up and forward, change **Orient Forward** (pan) and **Orient Up** (tilt) in the model. Then go back and click the effect to see the change.
6. Pan and tilt the head with the effect. If it moves the wrong way, tick **Reverse Rotation** for that motor.

A DMX effect sends the channel values directly, so 0 points the head to its Zero position. The Moving Head effect adds the offset to Home.

{% hint style="info" %}
**iPad:** The iPad has the same properties. To send test values to a real head, it needs a network controller. It can't send to a USB or serial DMX adapter.
{% endhint %}

## Parameters

| Property | Description |
| --- | --- |
| Fixture | The place of this head in the row, MH1 to MH8. It tells xLights where each head is, so that a Fan knows how to space out the heads. You can give more than one head the same place. |
| # Channels | How many channels the fixture uses (1 to 512, default 8). |
| Number of Fixed Channels | Channels that are held at a value you set. See [Fixed channels](../dmx-model.md#fixed-channels). |
| PanMotor, TiltMotor | See the next table. |
| Color Properties, Dimmer Properties, Shutter Properties | See [Color](../dmx-model.md#color) and [Shutter](../dmx-model.md#shutter). |
| Beam Properties | How the beam is drawn in the preview: **Beam Display Length** (0 to 100, default 4), **Beam Display Width** (0.01 to 150, default 4), **Beam Orientation** (0 to 360 degrees) and **Beam Y Offset** (0 to 500, default 17). |
| Zoom, Iris, Focus & Frost | See [Zoom, iris, focus and frost](../dmx-model.md#zoom-iris-focus-and-frost). |
| Gobo Wheels | Up to two gobo wheels with named slots, shake and rotation. See [Gobo Support](../dmx-model.md#gobo-support). The gobos are chosen on the **Beam** page of the Moving Head effect. |
| Prism | See [Prism](../dmx-model.md#prism). |
| BaseMesh, YokeMesh, HeadMesh | The 3D objects used to draw the head. See [3D meshes](#3d-meshes). |
| Position Zones | See [Position Zones](#position-zones). |

The pan and tilt motors have these settings:

| Property | PanMotor | TiltMotor |
| --- | --- | --- |
| Channel (Coarse) | Required. The main pan channel (0 to 512). | Required. The main tilt channel (0 to 512). |
| Channel (Fine) | For 16 bit heads. 0 = not used. | For 16 bit heads. 0 = not used. |
| Min Limit (deg) | How far the head may pan to the left from facing forward (-180 to 0, default -180). | How far the head may tilt backward from facing up (-180 to 0, default -180). |
| Max Limit (deg) | How far the head may pan to the right from facing forward (0 to 180, default 180). | How far the head may tilt forward from facing up (0 to 180, default 180). |
| Range of Motion (deg) | How far the head pans when the channel goes from 0 to 255 (default 540). | How far the head tilts when the channel goes from 0 to 255 (default 180). |
| Orient to Zero (deg) | Turns the drawing to match the head at value 0 (0 to 360). | Turns the drawing to match the head at value 0 (0 to 360). |
| Orient Forward (deg) / Orient Up (deg) | The angle from the Zero position to facing forward (0 to 360, default 90). | The angle from the Zero position to pointing up (0 to 360, default 90). |
| Slew Limit (deg/sec) | How fast the real head can pan, so that the preview matches it (0 to 500, default 180). | How fast the real head can tilt (0 to 500, default 180). |
| Speed Channel | The fixture's pan/tilt speed channel, if it has one (0 to 512). In the preview it scales the Slew Limit. 0 = always full speed. | The same for tilt. |
| Reverse Rotation | Tick it if the head moves counter-clockwise when the channel goes from 0 to 255. | Tick it if the head moves counter-clockwise when the channel goes from 0 to 255. |
| Upside Down | Tick it if the head is mounted upside down. | Tick it if the head is mounted upside down. |

{% hint style="info" %}
The limits apply to the Moving Head effect. A DMX effect can still send the head anywhere.
{% endhint %}

## 3D meshes

The head is drawn with three OBJ objects: the base, the yoke that pans and the head that tilts. The default ones suit most fixtures.

| Property | Description |
| --- | --- |
| ObjFile | The OBJ file to draw. |
| Mesh Only | Draws only the wire frame of the object. |
| Brightness | The brightness of the object in the preview (0 to 100). |
| Offset X, Offset Y, Offset Z | Moves the object. |
| ScaleX, ScaleY, ScaleZ | Changes its size. |
| RotateX, RotateY, RotateZ | Turns it (-180 to 180). YokeMesh and HeadMesh have no RotateZ. |

{% hint style="info" %}
**iPad:** Under **3D Meshes** you can choose the files (**Base Mesh**, **Yoke Mesh** and **Head Mesh**). Change the other mesh settings on a computer.
{% endhint %}

## Position Zones

A position zone sets one channel to a value while the head points into an area. The usual use is to turn the light off while the beam would hit a neighbor's window or a road: make a zone for that area that sets the dimmer channel to 0.

1. Select the model on the **Layout** tab. Under **Position Zones**, click **Zones** and open the editor.
2. Click **Add Zone** and fill in the row.
3. Click **OK**.

{% hint style="info" %}
**iPad:**

1. Select the model in the Layout Editor and tap the pencil in its **Zones** row.
2. Tap **Add Zone** and set the values. Swipe a zone to delete it.
3. Tap **Save**.

The iPad has no labels, import or export for zones.
{% endhint %}

![The Position Zones window with one zone that turns the dimmer off](<../../../../.gitbook/assets/layout-dmx-position-zones.png>)

| Column | Description |
| --- | --- |
| Label | A note for yourself. |
| Pan Min, Pan Max | The pan values of the area (0 to 255). |
| Tilt Min, Tilt Max | The tilt values of the area (0 to 255). |
| Channel | The channel of this model to set (1 to 512). |
| Value | The value to set it to (0 to 255). |

Pan and tilt are the values of the coarse pan and tilt channels, not degrees. To find them, aim the head at the corners of the area and read the two channels.

**Delete Zone** removes the selected zone. **Import Zones...** copies zones from another Moving Head Adv model in the show to this one. **Export Zones...** copies zones of this model to one or more other Moving Head Adv models. You tick the zones to copy.

Two settings in [Preferences > Other](../../../chapter-five-menus/file/settings/other.md) belong to zones:

* **Enable Position Zones** (default on) turns all zones on or off.
* **Show Zone Indicator in Preview** (default off) draws an orange ring around the yoke while the head is in a zone. On the iPad, use the **Zones** button in the display options of the Layout Editor.

{% hint style="warning" %}
A zone changes the channel when the sequence is rendered, so render again after you change a zone. Do not rely on zones alone where a beam could dazzle drivers or pilots. Aim or block the fixture so that it can't reach them.
{% endhint %}
