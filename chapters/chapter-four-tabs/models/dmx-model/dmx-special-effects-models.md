# DMX Special Effects Models

These models are for DMX machines that make fire, sparks, smoke, snow, bubbles or water jets: **Fountain**, **Cold Spark**, **Flame**, **CO2 Jet**, **Smoke Machine**, **Snow Machine** and **Bubble Machine**. The preview draws what the machine puts out, so you can see the show before you connect anything.

![A fountain, a flame machine and a cold spark machine playing in the House Preview](<../../../../.gitbook/assets/layout-dmx-emitters-preview.png>)

## Safety first

{% hint style="danger" %}
**xLights is not a safety device.** Flames, cold sparks and CO2 jets can burn, blind, freeze or suffocate people and can start fires. A wrong channel, a wrong address, a network fault or a bug can fire a machine or fail to stop it. None of the settings on this page protect people.

* Follow the machine's manual, its safety distances, and the laws and permits that apply where you are.
* Have a trained operator who can see the machines and stop them with an emergency stop or by cutting the power or fuel. That stop must not depend on xLights, the network or DMX.
* Keep the fuel, the CO2 or the power off while you program, test or address the machines, and whenever people are near them.
{% endhint %}

These settings of xLights help you to avoid mistakes while you program:

| Setting | What it does |
| --- | --- |
| **Enable SFX Output (flame, spark, CO2)** | Default off. While it is off, xLights sends 0 to every Flame, Cold Spark and CO2 Jet model when it outputs to lights, so that you can test a sequence with the machines connected. |
| **Allow Pixel Effects To Fire** (on each Flame, Cold Spark and CO2 Jet model) | Default off. While it is off, a normal effect on a group, on a submodel or with the **Per Head** render style can't fire the machine. When it is on, any lit pixel fires it. See the warning below for other render styles. |
| Safety channel (Flame) or arm channel (Cold Spark) | The machine fires only while this channel is within a range that you set. |
| Limits such as **Max Burn (s)** and **Max Duty (%)** | **Tools > Check Sequence** warns when a sequence goes over them. They don't stop the machine. |

**Enable SFX Output** is in [Preferences > Output](../../../chapter-five-menus/file/settings/output.md).

{% hint style="info" %}
**iPad:** In the Layout Editor, open the **Controllers** tab with no controller selected. **Enable SFX Output (flame, spark, CO2)** is under **Global Output Settings**. It is stored on that iPad and is off until you turn it on there.
{% endhint %}

{% hint style="danger" %}
Know the limits of **Enable SFX Output**:

* It covers only what this copy of xLights sends. A sequence that is played by FPP or by another player fires the machines whatever this setting says.
* It covers only models of the types Flame, Cold Spark and CO2 Jet. A fire machine that is set up as a General model or as any other type is not covered.
{% endhint %}

{% hint style="danger" %}
Know the limits of **Allow Pixel Effects To Fire**:

* It doesn't stop the DMX effect or the SFX effect. Both are made to fire the machine.
* It doesn't cover a normal effect that you put directly on the machine's own row with a render style other than **Per Head**, such as **Default**. Some effects, for example Plasma, Butterfly and Video, then write straight to the channels and can fire the machine. Use only the DMX effect or the SFX effect on that row, or set the render style to **Per Head**.
{% endhint %}

## Add a machine

On the **Layout** tab, click the **DMX** button, choose the type and draw the model in the preview. On the iPad, choose it in the **Add Model** list of the Layout Editor, where the names start with "DMX".

![The menu of the DMX button with all DMX model types](<../../../../.gitbook/assets/layout-dmx-add-menu.png>)

One model can stand for several machines or nozzles that are the same. A new Fountain has 5 nozzles, a new Cold Spark, Flame or CO2 Jet has 2 heads, and a new smoke, snow or bubble model has 1 machine.

Set the channels to match the fixture's manual:

1. Set the number of heads and the **Arrangement**.
2. Turn the channels of the machine on or off, such as **Tilt Channel** or **16 Bit Height**, until each head has the same channels as the real one.
3. Set **Channel Layout**: **Per ...** if all channels of head 1 come first, then those of head 2; **Grouped by Function** if the same channel of all heads comes first.
4. Compare **# Channels** with the manual. xLights works it out from the settings, so you can't type it.
5. With the fuel, gas or spark material off, check that each channel does what you expect.

## Settings of all machines

The word for a head is different for each type: **Nozzle** (Fountain), **Head** (Flame and Cold Spark), **Jet** (CO2 Jet) or **Machine** (Smoke, Snow and Bubble). The tables below use "Head". Some rows appear only for the types that use them, or only when another setting is on.

| Property | Description |
| --- | --- |
| # Heads | How many heads the model has (1 to 128). |
| Arrangement | How the heads are placed: Line (default), Ring, Ring With Center, Square or Grid. |
| Reverse Numbering | Counts the heads the other way. Rings and squares are numbered clockwise seen from above, lines and grids from left to right. |
| Draw Pool | Draws a pool under the heads (default off). |
| 16 Bit Height | Uses two channels for the height (default off). Shown only with a height channel. |
| Pan Channel, Tilt Channel | Tick them if the heads can be aimed by DMX (default off). |
| Channel Layout | **Per Head** or **Grouped by Function**. See above. |
| # Channels | The number of channels. Read-only. |
| Max Height (m) or Throw (m) | How high or far the output reaches at full (0.1 to 200). |
| Height Curve | How the height follows the channel (0.1 to 5, default 1). For a pump on a variable frequency drive, try a value closer to 2. |
| Start Value | The channel value at which output starts (0 to 254, default 0). |
| Max Value | The channel value for full output (1 to 255, default 255). |
| Pump Response (ms) or Response (ms) | How long the output takes to follow the channel (0 to 30000). |
| Spray Angle | How wide the output spreads, in degrees (0 to 90). |
| Fixed Tilt | The tilt of heads without a tilt channel (-85 to 85 degrees). |
| Fixed Pan | The direction of the tilt for heads without a pan channel (-360 to 360 degrees). 0 is to the right, 90 is toward the front. |
| Aim Pattern | Same, Outward, Inward or Alternate: how the aim differs from head to head. |
| Pan Range | How far a head pans from value 0 to 255 (0 to 720 degrees, default 180). |
| Tilt Range | How far a head tilts from value 0 to 255 (0 to 170 degrees, default 60). |
| Motion Response (ms) | How long the pan and tilt take to follow their channels (0 to 30000, default 1000). |
| Number of Fixed Channels | Channels that are held at a value you set. See [Fixed channels](../dmx-model.md#fixed-channels). |

These settings do more than change the preview. **Start Value**, **Max Value** and **Height Curve** also change the values that are sent. Normal effects use the first two, and the SFX effect uses all three. The SFX effect also starts a machine earlier by its response time, so that the output is on time. The height, response and spray settings start with values that suit the type:

| Type | Height or throw (m) | Response (ms) | Spray Angle |
| --- | --- | --- | --- |
| Fountain | 3 | 1000 | 4 |
| Cold Spark | 3 | 300 | 15 |
| Flame | 3 | 60 | 20 |
| CO2 Jet | 6 | 30 | 12 |
| Smoke Machine | 3 | 300 | 30 |
| Snow Machine | 6 | 500 | 35 |
| Bubble Machine | 3 | 400 | 40 |

## Fountain

![A Fountain selected in the 3D preview with its properties](<../../../../.gitbook/assets/layout-dmx-fountain-properties.png>)

Each nozzle has a height channel for the pump and can have a valve and lights.

| Property | Description |
| --- | --- |
| Valve Channel | Adds a valve channel to each nozzle (default off). The valve is open at 128 and above. |
| Lights | None, RGB (default) or RGBW. |
| Stream | **Spray** (default) or **Laminar**, a smooth clear stream. |
| Splash | Draws the splash where the water lands (default on). |
| Center Max Height (m) | The height of the center nozzle of a **Ring With Center** (0 to 200). 0 = the same as the others. |
| Pump Fall (ms) | How long the water takes to drop when the pump slows down (0 to 30000, default 0). |
| Instant Rise (%) | How much of the height is reached at once (0 to 100, default 0). |
| Pump Delay (ms) | The time before the pump reacts (0 to 5000, default 0). |
| Min Pump Restart (s) | Check Sequence warns when a pump starts again sooner than this (0 to 600, default 10). Restarting a pump too often overheats it. Shown without a valve channel. |
| Min Valve Cycle (ms) | Check Sequence warns when a valve opens again sooner than this (0 to 10000, default 250). Switching a valve too fast causes water hammer. Shown with a valve channel. |

A new fountain gets submodels that make it easy to sequence: **Pumps**, **Valves**, **Lights** and **White**, and parts such as **Perimeter**, **Center**, **Front**, **Back**, **Left** and **Right**. Which ones you get depends on the channels and the arrangement. To add them to a fountain you already have, open its [SubModels](../../sub-models.md), click **Import** and choose **Add Default SubModels**. When you change the nozzles or channels of a fountain, these submodels change with it. A submodel that you edited or made yourself keeps its old channel numbers, so check it.

{% hint style="warning" %}
Water and mains power are a dangerous mix. Have pumps and lights in or near water installed with the ground fault protection that your local rules require.
{% endhint %}

## Flame

![The properties of a Flame model with the Safety Channel and safety mode rows](<../../../../.gitbook/assets/layout-dmx-flame-properties.png>)

| Property | Description |
| --- | --- |
| Fire Mode | **On/Off** (default): the fire channel fires at 128 and above. **Variable Height**: the channel sets the height. |
| Safety Channel | The unit has a safety channel (default on). |
| Safety Window Min, Safety Window Max | The unit can fire only while its safety channel is within this range (0 to 255, default 102 to 204). |
| Safety On Value | The value xLights sends to make the unit ready (0 to 255, default 153). |
| Allow Pixel Effects To Fire | See [Safety first](#safety-first) (default off). |
| Safety Mode | When xLights turns the safety channel on. See [Safety and arm channels](#safety-and-arm-channels). |
| Safety Channel Position | Where that channel is. See [Safety and arm channels](#safety-and-arm-channels). |
| Flame Style | **Projector**, a jet of flame, or **Poofer**, a ball of fire that rises. |
| Burn-Off Time (s) | Poofer only. How long the fireball lasts (0.2 to 5, default 1.2). |
| Rise Speed (m/s) | Poofer only. How fast it rises (0 to 10, default 3). |
| Max Burn (s) | The longest single burn (0 to 600, default 5). 0 = not checked. |
| Max Duty (%) | The largest share of any minute that the unit may burn (0 to 100, default 50). 0 or 100 = not checked. |
| Max Burn, All Heads (s) | The longest time all heads may burn together (0 to 600, default 0 = not checked). |
| Require Safety | Check Sequence warns if the model fires without a safety channel (default on). |

Set the safety window, the on value and the limits from the manual of your unit. The defaults are only examples.

## Cold Spark

![The properties of a Cold Spark model](<../../../../.gitbook/assets/layout-dmx-cold-spark-properties.png>)

| Property | Description |
| --- | --- |
| Fire Mode | **Variable Height** (default): the channel sets the height. **On/Off**: the channel only fires. |
| Fire At Value | The value at which an On/Off machine fires (0 to 254). 0 means 128. |
| Arm Channel | The machine has an arm channel (default on). |
| Arm Window Min, Arm Window Max | The machine can fire only while its arm channel is within this range (0 to 255, default 240 to 255). |
| Arm On Value | The value xLights sends to arm the machine (0 to 255, default 250). |
| Allow Pixel Effects To Fire | See [Safety first](#safety-first) (default off). |
| Arm Mode, Arm Channel Position | See [Safety and arm channels](#safety-and-arm-channels). |
| Spark Burn Time (ms) | How long a spark glows in the preview (100 to 10000, default 1500). |
| Ignition Delay (ms) | The time between the trigger and the first sparks (0 to 5000, default 0). |
| Min Trigger (ms) | The shortest trigger the machine reacts to (0 to 10000, default 0). |
| Max Fire (s) | The longest time it may fire without a break (0 to 600, default 30). |
| Min Time Between Shots (s) | The shortest break between two shots (0 to 600, default 0). |
| Warm-Up Time (s) | How long the machine must be armed before it can fire (0 to 1800, default 300). |

"Cold" sparks can still burn skin and set things on fire. Keep the distance that the manual gives.

## CO2 Jet

Each jet has one valve channel. The valve is open at 128 and above. There is no arm channel.

| Property | Description |
| --- | --- |
| Allow Pixel Effects To Fire | See [Safety first](#safety-first) (default off). |
| Min Valve Cycle (ms) | Check Sequence warns when the valve opens again sooner than this (0 to 10000, default 100). |
| Max Blast (s) | Check Sequence warns about a longer blast (0 to 600, default 3). A long blast can freeze the valve and the hose and empties the tank fast. |

{% hint style="danger" %}
CO2 displaces the air you breathe and can suffocate people. Use it only where there is enough ventilation. The jet is also cold enough to cause frostbite.
{% endhint %}

## Smoke, Snow and Bubble Machines

These machines have an output channel and, for snow and bubbles, can have a fan channel. They have no arm channel, and **Enable SFX Output** doesn't hold them back.

| Property | Machine | Description |
| --- | --- | --- |
| Smoke Style | Smoke | **Fog**, or **Low Fog** that stays near the ground. |
| Fan Channel | Snow, Bubble | The machine has a fan channel (default on for snow, off for bubbles). |
| Fan Mode | Snow, Bubble | **Held On All Sequence**, **Follows Output** (default) or **DMX Effect Only**. |
| Fan Level | Snow, Bubble | The value sent to the fan (0 to 255, default 255). |
| Drop Height (m) | Snow, Bubble | How far the snow or bubbles fall in the preview (0 to 100, default 4 for snow and 2.5 for bubbles). |
| Min Fan | Snow, Bubble | Check Sequence warns if the machine runs with the fan below this value (0 to 255, default 64). |
| Lights | Bubble | None (default) or RGB. When you choose RGB, the model gets a **Lights** submodel. |
| Haze Channel | Bubble | The machine can also make haze (default off). |
| Haze With Pixel Effects | Bubble | Normal effects also turn on the haze (default off). |
| Bubble Size (cm) | Bubble | The size of the bubbles in the preview (0.5 to 50, default 4). |
| Haze Warm-Up (s) | Bubble | Check Sequence warns if haze is used sooner than this after the start of the sequence (0 to 1800, default 0). |
| Max Run (s) | All three | Check Sequence warns if the machine runs longer without a break (0 to 3600, default 30 for smoke and 0 for snow and bubbles). 0 = not checked. |

{% hint style="warning" %}
Smoke, snow and bubble fluid make the ground slippery, and thick smoke hides steps, cables and cars. Keep them away from roads and paths.
{% endhint %}

## Safety and arm channels

The Flame calls this channel **Safety** and the Cold Spark calls it **Arm**.

**Safety Channel Position** or **Arm Channel Position** is where the channel is:

| Position | Meaning |
| --- | --- |
| One Per Head | Each head has its own channel (default). |
| Shared, Before the Heads | One channel for all heads, at the start of the model. |
| Shared, After the Heads | One channel for all heads, at the end of the model. |
| Shared, At Its Own Address | One channel somewhere else. Type its address in the **Safety Address** or **Arm Address** row that appears, for example `1201`, `#2:17` (universe 2, channel 17), `>Controller:5` or `@Model:1`. |

**Safety Mode** or **Arm Mode** is when xLights turns it on:

| Mode | Meaning |
| --- | --- |
| Held On All Sequence | The channel is on in every frame of every sequence (default). |
| Follows Fire | The channel is on only while a normal effect or the SFX effect fires the head. If the heads share one channel, it is held on all the time. |
| DMX Effect Only | xLights never turns it on by itself, and the SFX effect doesn't turn it on either. Add a DMX effect for it. |

{% hint style="danger" %}
With **Held On All Sequence**, the machine is ready to fire during the whole of every sequence that is rendered with this model in the show, including sequences that never use it and the .fseq files that a player plays. Use **DMX Effect Only** if you want the machine armed only at the times you choose.
{% endhint %}

## Making them move

There are three ways to control these machines:

* The [SFX effect](../../../../effects/off/sfx.md) is made for them. You choose when and how they fire, and it keeps to the limits that you set on the model.
* The [DMX effect](../../../../effects/off/dmx.md) sets the value of every channel directly.
* Normal pixel effects, with the **Per Head** render style. The model is then a small picture with one pixel for each head. The brightness of a pixel sets the height, and its color sets the lights. Any lit pixel opens the valve. For Flame, Cold Spark and CO2 Jet, this works only with **Allow Pixel Effects To Fire** turned on.

In a model group, each head is always one pixel.

With normal effects in a group or with **Per Head**, heads that can pan and tilt stay at their fixed aim. Use the DMX or SFX effect to move them.

{% hint style="info" %}
To try it, put an On effect that fades in on a fountain and set the render style to **Per Head**. The water rises as the effect gets brighter.
{% endhint %}

### Combining layers

When you have several layers on one of these models, the **DMX Channels** setting in [Layer Blending](../../../chapter-four-sequencer/layers/layer-blending.md) sets which channels a layer writes:

| DMX Channels | The layer controls |
| --- | --- |
| All | Everything (default) |
| Output Only | Only the water, fire or other output |
| Lights Only | Only the lights |

The channels that a layer leaves out stay as the layers below set them. For example, put a chase with **Output Only** above a slow color change with **Lights Only**.

## Check the sequence

Before you use a sequence with real machines, run **Tools > Check Sequence**. It lists burns, blasts and runs that are longer than the limits, shots that are too close together, fire while the safety or arm channel is outside its window, and cold spark shots before the machine has warmed up. A clean result does not mean that the show is safe. Watch the first run with the machines at a safe distance and a hand on the emergency stop.
