# Output

## Output

![](<../../../../.gitbook/assets/preferences-output.png>)

### Use Frame Sync

To use ArtNET or E1.31 frame synchronization then you need to enable it using this option. When enabled xLights will emit at the end of the frame a sync packet which supported controllers will use to trigger light output. This can make your show look a lot sharper but very few controllers support these packets.

For ArtNET you just need to select this option.

For E1.31 you also need to set a universe number on the controller tab … this universe number needs to be a universe you are not otherwise using.

![](<../../../../.gitbook/assets/image (765).png>)

### Force Local IP

By default xLights automatically selects which network interface to send out network data on and sometimes it selects the wrong one. To force xLights to send to a particular adapter select this option and select the IP Address of the adapter you want to use. Select the top blank line to disable forced IP mode and return to the default option of auto.

![](<../../../../.gitbook/assets/image (464).png>)

### Duplicate Frames To Suppress

![](<../../../../.gitbook/assets/image (142).png>)

This selection allows xLights to "skip" frames that contain the same data as the previous frame. This can help with lagging, as it will reduce network traffic. xSchedule will also use this setting when outputting data.

### API Port

Turns on the automation port: *Disabled*, *Port A (49913)* or *Port B (49914)*. Scripts, the `xlDo` tool and AI assistants (through MCP) use it to control xLights. When using the Jukebox Panel with xFade or xSchedule, it also determines which instance of xLights to select the effect from. (Older versions called this setting **xFade/xSchedule**.)

### API Edit Approval

Who needs your approval before changing anything through the automation port: *Auto* (the default; web pages and other computers, and live editing by programs on this computer), *Always*, or *Never*.

### API Access From

*This computer only* (the default) or *Other computers too*.

See [Automation and AI Assistants](../../tools/automation-and-ai-assistants.md) for what these settings do.
