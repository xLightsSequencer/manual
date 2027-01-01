# DMX Servo and Skull Models

These models are for props that move: animated figures, doors, lids, waving arms and talking skulls. xLights sends the position of each servo or air cylinder on DMX channels, and the preview shows the movement.

| Type | Use it for |
| --- | --- |
| Servo | Up to 24 servos, drawn with flat pictures |
| Servo 3D | Up to 24 servos, drawn with 3D objects |
| Skull | A skull with a jaw, pan, tilt, nod and moving eyes |

To add one, click the **DMX** button on the **Layout** tab, choose the type and draw the model in the preview. **Servo 3D** is in the menu only while the preview is in 3D. On the iPad, choose **DMX Servo**, **DMX Servo 3D** or **DMX Skull** in the **Add Model** list of the Layout Editor.

{% hint style="danger" %}
Servos and air cylinders can pinch, hit and crush, and they start without warning. xLights is not a safety device. Keep moving parts out of reach of visitors, and turn off the power and the air before you work on a prop.
{% endhint %}

## Servo

A new Servo model has one servo and 2 channels.

| Property | Description |
| --- | --- |
| # Channels | How many channels the model uses. |
| Number of Fixed Channels | Channels that are held at a value you set. See [Fixed channels](../dmx-model.md#fixed-channels). |
| Num Servos | How many servos the model has (1 to 24). |
| 16 Bit | Uses two channels for each servo, for finer movement. |
| Brightness | The brightness of the pictures in the preview (0 to 100). |
| Transparency | How see-through the pictures are (0 to 100). |
| Servo1, Servo2 and so on | The settings of each servo. See [Servo settings](#servo-settings). |
| Static image and motion image | For each servo, a picture that stays still and a picture that moves, with their offset, scale and rotation. |

{% hint style="info" %}
**iPad:** **Num Servos** is called **# Servos**.
{% endhint %}

## Servo 3D

![A Servo 3D model in the 3D preview with its properties](<../../../../.gitbook/assets/layout-dmx-servo-3d-properties.png>)

The Servo 3D model is drawn with OBJ objects. A **static mesh** is a part that doesn't move, such as a body. A **motion mesh** is a part that a servo moves, such as an arm.

1. Select the model on the **Layout** tab. Click **Servo Config** and open the **Servo Setup** window.
2. Set the number of **Servos**, **Static meshes** and **Motion meshes** (up to 24 of each). There can be as many motion meshes as servos.
3. Tick **Use 16-bit channels** for finer movement with two channels for each servo. Changing this renumbers the channels of all servos.
4. Click **OK**.
5. Choose the OBJ files. A new model has none, so you see almost nothing in the preview. Open **StaticMesh1** and **MotionMesh1** in the properties and set **ObjFile** for each.

{% hint style="info" %}
**iPad:** There is no setup window. Set **# Servos**, **# Static Meshes**, **# Motion Meshes** and **16-bit Servos** directly in the properties of the model.
{% endhint %}

![The Servo Setup window](<../../../../.gitbook/assets/layout-dmx-servo-setup.png>)

| Property | Description |
| --- | --- |
| # Channels | How many channels the model uses. It is raised by itself if the servos need more. |
| Number of Fixed Channels | Channels that are held at a value you set. See [Fixed channels](../dmx-model.md#fixed-channels). |
| Servo Config | Opens the **Servo Setup** window. |
| Show Pivot Axes | Draws lines through the point that each part turns around, to help you to set the pivot offsets. |
| Servo1, Servo2 and so on | The settings of each servo. See [Servo settings](#servo-settings). |
| StaticMesh and MotionMesh | The OBJ file of each part, with its brightness, offset, scale and rotation. |
| Servo Linkage | Which mesh each servo moves. By default servo 1 moves mesh 1, servo 2 moves mesh 2, and so on. Link two servos to the same mesh to move it in two directions. |
| Mesh Linkage | Which other mesh carries each motion mesh. For example, link the mesh of the lower arm to the mesh of the upper arm, so that the lower arm moves with it. |

{% hint style="info" %}
**iPad:** You can choose the mesh files, but not their offset, scale and rotation. Set those on a computer.
{% endhint %}

## Servo settings

| Property | Description |
| --- | --- |
| Channel | The channel of the servo (0 to 512). With 16 bit, the next channel is the fine channel. |
| Min Limit, Max Limit | The lowest and highest value the servo may get (0 to 255, or 0 to 65535 with 16 bit). |
| Range of Motion | How far the part moves between the limits (default 180). |
| Servo Style | The direction of the movement: **Translate X**, **Translate Y** or **Translate Z** to slide, **Rotate X**, **Rotate Y** or **Rotate Z** to turn. |
| Pivot Offset X, Y and Z | The point that the part turns around. Shown for the Rotate styles. |
| Drive | What moves the part. See [Servos and air cylinders](#servos-and-air-cylinders). |
| Travel Time (ms) | How long a servo needs from one limit to the other (0 to 60000, 0 = instant). The preview moves at that speed. |

{% hint style="warning" %}
Find the limits of each servo with the prop's linkage off or loose. A servo that is driven past the end of its travel can break the prop or burn out.
{% endhint %}

If the model is on a controller that can drive servos itself, more rows appear:

| Property | Description |
| --- | --- |
| Contoller Min Limit, Controller Max Limit | The shortest and longest pulse that the controller sends, in microseconds (0 to 50000, default 1000 and 2000). The first one is spelled this way on the screen. |
| Controller Reverse | Turns the direction around. |
| Controller Zero Behavior | What the controller does when the channel is 0: **Hold** (default), **Min**, **Max**, **Center** or **Stop PWM**. |
| Controller DataType | How the controller reads the value: **Scaled** (default), **Absolute**, **1/2 Absolute** or **2x Absolute**. |

{% hint style="info" %}
**iPad:** The pulse lengths are called **Controller Min Pulse (us)** and **Controller Max Pulse (us)**. The zero behavior, the data type and the pivot offsets are not shown. Set them on a computer.
{% endhint %}

### Servos and air cylinders

| Drive | Meaning |
| --- | --- |
| Proportional | A servo that goes to the position of the channel. |
| Pneumatic | An air cylinder with one valve and a spring. It is out while the channel is at half or more, and goes back when it is lower. |
| Pneumatic Double | An air cylinder with one valve to extend and one to retract. It stays where it is while both are off. |

For a cylinder, these rows replace the travel time:

| Property | Description |
| --- | --- |
| Extend Time (ms), Retract Time (ms) | How long the stroke takes each way (default 300). |
| Retract Channel | The channel of the second valve. Pneumatic Double only. |
| Air Supply | A name for the compressor or tank. Give cylinders that share one the same name. |
| Air Max | How many cylinders may move at once on that supply (0 to 512, 0 = not checked). |

**Tools > Check Sequence** warns when a servo is asked to move faster than its travel time, when a cylinder is sent back before its stroke is finished, when too many cylinders use one air supply, and when a cylinder is still out at the end of the sequence.

## Skull

![A Skull model with the Skull Setup window](<../../../../.gitbook/assets/layout-dmx-skull-setup.png>)

A new Skull has 26 channels and all of its servos.

1. Select the model on the **Layout** tab. Click **Skull Config** and open the **Skull Setup** window.
2. Tick the servos that your skull has: **Jaw**, **Pan**, **Tilt**, **Nod**, **Eyes left and right** and **Eyes up and down**.
3. Tick **Eye color channels** if the eyes have color, and **Use 16-bit channels** if the servos use two channels each.
4. For a Skulltronix skull, tick **Set up as a Skulltronix skull**. **OK** then replaces the channels, ranges and angles of the servos with the Skulltronix ones.
5. Click **OK**.

{% hint style="info" %}
**iPad:** There is no setup window. Turn the servos on or off under **Servo Enables** in the properties of the model. For a Skulltronix skull, tap **Apply Skulltronix Preset**. The servos have no **Range of Motion** or **Servo Style** rows. Set those on a computer.
{% endhint %}

| Property | Description |
| --- | --- |
| # Channels | How many channels the skull uses (default 26). |
| Number of Fixed Channels | Channels that are held at a value you set. See [Fixed channels](../dmx-model.md#fixed-channels). |
| Skull Config | Opens the **Skull Setup** window. |
| Mesh Only | Draws only the wire frame of the skull. |
| Jaw, Pan, Tilt, Nod and eye servos | The settings of each servo. See [Servo settings](#servo-settings). |
| Orientation Properties | The angle of each part at rest in the preview (-360 to 360). |
| Eye Brightness Channel | The channel for the brightness of the eyes (0 to 512, 0 = none). |
| Eye color channels | The channels for the color of the eyes. |

## Effects on servos and skulls

The [Servo effect](../../../../effects/off/servo.md) is made for these models. It moves one servo to a position or along a curve. The [DMX effect](../../../../effects/off/dmx.md) sets every channel directly.

You can also use normal effects with the **Per Servo** render style. The model is then a small picture with one pixel for each servo. The brightness of a pixel moves the servo between its **Min Limit** and **Max Limit**. A cylinder is out at half brightness or more. In a model group, each servo is always one pixel, so a chase over a group can move a row of props one after the other.

A servo model with two or more servos gets a submodel for each servo. A new skull gets one for the **Eyes** and one for each servo. Put effects on them to control one part at a time. To add them to a model you already have, open its [SubModels](../../sub-models.md), click **Import** and choose **Add Default SubModels**.

## Motion Parent and Motion Part

Lights that are mounted on a moving part can move with it in the preview. An example is a string of pixels on an arm.

![The Motion Parent and Motion Part rows in the properties of a model](<../../../../.gitbook/assets/layout-motion-parent-row.png>)

1. Lay the model with the lights out over the moving part, at the part's rest position.
2. In the properties of that model, set **Motion Parent** to the servo, skull or light bar.
3. Set **Motion Part** to the part it is mounted on.

| Motion Parent | Motion Part |
| --- | --- |
| Servo | **Servo 1**, **Servo 2** and so on |
| Servo 3D | **Mesh 1**, **Mesh 2** and so on |
| Skull | **Head** or **Jaw** |
| Light bar with tilt | **Tilt** |

Any model can have a motion parent. It only changes how the preview looks, not what is sent to the lights. The iPad has the same two rows in the **Model** section of the properties.
