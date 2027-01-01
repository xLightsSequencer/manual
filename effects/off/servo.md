# Servo

![Icon](<../../.gitbook/assets/image (394).png>)

![Sequencer Grid](<../../.gitbook/assets/image (557).png>)

![Settings of the Servo effect](<../../.gitbook/assets/effect-servo-settings.png>)

The Servo Effect is intended to drive servo motors. Select the DMX channel to use and the value. It supports both 8 bit and 16 bit values. 16 bit will use two channels of data. How to set up the models is on the [DMX Servo and Skull Models](../../chapters/chapter-four-tabs/models/dmx-model/dmx-servo-and-skull-models.md) page.

You set a start and end value for the position; the effect moves the servo from one to the other over its duration. For more complex movement, use a Value Curve. Alternatively the position can be driven from a timing track for lip-sync style animation.

| **Options/Setting** | **Description** |
| --- | --- |
| **Base Channel** | Selects which channel on the DMX model to control. The channel list is populated from the model's node names. |
| **16 bit** | When enabled, outputs a 16-bit value across two channels (coarse and fine) for higher precision servo positioning. When disabled, uses a single 8-bit channel. On by default. |
| **Use Timing Track** | When enabled, the servo position is driven by phoneme data from a timing track instead of the start and end values, useful for lip-sync animations. Off by default. |
| **Timing Track** | Selects which timing track to use when **Use Timing Track** is enabled. The list shows only tracks with lyrics, words and phonemes. |
| **Start** | Position at the start of the effect, in percent of the range that is set in the model (0 to 100, default 0). Has a value curve. When you turn the curve on, it gives the position for the whole effect, the setting is called **Value**, and **End** is not used. |
| **End** | Position at the end of the effect (0 to 100, default 0). |
| Link button beside **Start** | Also writes the start value into **End** of the Servo effect before this one on the same row, so that the servo doesn't jump. |
| Link button beside **End** | Also writes the end value into **Start** of the next Servo effect on the row. |
| **Sync** | Keeps **Start** and **End** the same, to hold a position. |
| **Equal** | Copies **Start** to **End**. |
| **Swap** | Exchanges **Start** and **End**. |

{% hint style="info" %}
**iPad:** The iPad has **Equal** and **Swap**, but no **Sync** and no link buttons.
{% endhint %}
