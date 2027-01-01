# Candle

![Icon](<../../.gitbook/assets/image (806) (1).png>)

![Sequencer Grid](<../../.gitbook/assets/image (899).png>)

![Settings of the Candle effect](<../../.gitbook/assets/effect-candle-settings.png>)

The Candle effect creates a flickering effect that simulates a candle. By default the color palette is not used and the flame is always an orange to reddish color. Tick **Use Palette** to use your own colors.

| **Options/Settings** | **Description** |
| -------------------- | --------------- |
| **Flame Agility** | How fast the flame flickers (1 to 10, default 2). Has a value curve. |
| **Wind Baseline** | How much wind there always is (0 to 255, default 30). A higher value knocks the flame down more often. Has a value curve. |
| **Wind Variability** | How often gusts of wind come (0 to 10, default 5). Has a value curve. |
| **Wind Calmness** | How calm the wind is (0 to 10, default 2). A higher value gives a steadier flame. Has a value curve. |
| **Per node** | Every pixel flickers on its own (default off). When off, the whole model is one flame. |
| **Use Palette** | Uses the palette instead of the orange and red flame colors (default off). The first color is the dim part of the flame and the second color the bright part. With one color, the flame fades between that color and black. |
