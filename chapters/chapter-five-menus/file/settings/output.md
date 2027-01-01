# Output

## Output

![The Output page of Preferences](<../../../../.gitbook/assets/prefs-output.png>)

{% hint style="info" %}
**iPad:** the settings for lights are in the Layout Editor. Open the **Controllers** tab with no controller selected and look under **Global Output Settings**. The automation settings are in **Settings > Automation**.
{% endhint %}

## Lights

The first three settings are also on the **Controllers** page of the Layout tab, when no controller is selected. They are the same settings, so you can change them in either place. See [Settings for All Controllers](../../../chapter-four-set-up/set-up.md#settings-for-all-controllers).

### Force Local IP

By default xLights automatically selects which network interface to send out network data on and sometimes it selects the wrong one. To force xLights to send to a particular adapter, select the IP address of the adapter you want to use. Select the top blank line to disable forced IP mode and return to the default option of auto.

![The Force Local IP list](<../../../../.gitbook/assets/output-force-local-ip.png>)

If this computer does not have the chosen address right now, for example because the adapter is unplugged, the list shows it with **(not available)**.

### Duplicate Frames To Suppress

![The Duplicate Frames to Suppress list](<../../../../.gitbook/assets/output-duplicate-frames.png>)

This selection allows xLights to "skip" frames that contain the same data as the previous frame. This can help with lagging, as it will reduce network traffic. xSchedule will also use this setting when outputting data.

Choose how many identical frames in a row can be skipped before a frame is sent again: **None** (the default), **10**, **20** or **40**. On the **Controllers** page you can type any number up to 1000. A number that is not in this list shows here as **None**, and saving this page then sets it to **None**. The setting is used only for controllers that have **Suppress Duplicate Frames** ticked.

### Use Frame Sync

To use ArtNet, E1.31, DDP or ZCPP frame synchronization, you need to enable it using this option. When enabled, xLights sends a sync packet at the end of each frame, which supported controllers use to trigger light output. This can make your show look a lot sharper, but very few controllers support these packets.

For ArtNet, DDP and ZCPP you just need to select this option.

For E1.31 you also need to set **E1.31 Sync Universe**. It is on the **Controllers** page of the Layout tab, when no controller is selected and **Controller Sync** is ticked. This universe number needs to be a universe you are not otherwise using. With 0, no E1.31 sync is sent.

![Controller Sync and E1.31 Sync Universe on the Controllers page](<../../../../.gitbook/assets/output-e131-sync-universe.png>)

**Controller Sync** on that page is the same setting as **Use Frame Sync**.

### Enable SFX Output (flame, spark, CO2)

Off by default. While it is off, xLights sends 0 to every Flame, Cold Spark and CO2 Jet model when it outputs to lights, so that you can test a sequence with the machines connected. Tick it only when the machines are allowed to fire.

{% hint style="danger" %}
This covers only what xLights sends. A sequence played by FPP still fires the machines.
{% endhint %}

See [DMX Special Effects Models](../../../chapter-four-tabs/models/dmx-model/dmx-special-effects-models.md) for what this setting covers and its limits.

## Automation API

See [Automation and AI Assistants](../../tools/automation-and-ai-assistants.md) for what these settings do.

### API Port

Turns on the automation port: **Disabled** (the default), **Port A (49913)** or **Port B (49914)**. Scripts, the `xlDo` tool and AI assistants (through MCP) use it to control xLights. When using the Jukebox Panel with xFade or xSchedule, it also determines which instance of xLights to select the effect from. If the port can't be opened, for example because another program uses it, the list says that it is not available. If xLights uses the other port for now, the list says that too. Your choice stays as it is. (Older versions called this setting **xFade/xSchedule**.)

### API Access From

Who can connect to the port: **This computer only** (the default) or **Other computers too**.

### API Edit Approval

Who needs your approval before changing anything through the automation port: **Auto (web pages and other computers)** (the default), **Always** or **Never**. **Auto** also asks before a program on this computer edits the open sequence or layout live.
