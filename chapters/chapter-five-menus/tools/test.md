# Test

## Test

The Test Lights window sends test patterns to your real lights. You can test anything from a single channel to a model, a group, a controller or the whole show. Open it with **Tools > Test**.

{% hint style="warning" %}
The computer that runs xLights must be able to reach your controllers, over a cable or over Wi-Fi. If another program or another computer is playing to the same controllers, stop it first.
{% endhint %}

{% hint style="warning" %}
Testing can flood your network with data, especially with multicast, and make other connections slow. You notice this most while you are in the Zoom Room for live help.
{% endhint %}

![Tools menu with Test marked](<../../../.gitbook/assets/tools-menu-test.png>)

Check that **Output to lights** is ticked. It is ticked every time you open the window. Untick it to stop sending without closing the window.

![The Test Lights window with Output to lights marked](<../../../.gitbook/assets/test-lights-output-to-lights.png>)

You choose what to test on the left and how to test it on the right. The preview shows the model in the row that you clicked, with its node numbers if **Node numbers** is ticked. xLights remembers your settings for the next time.

| Option | Description |
| --- | --- |
| **Output to lights** | Sends the test to your lights (on each time you open the window). |
| **Don't send data to unused outputs** | Sends only to the outputs that you are testing (default off). It keeps network traffic down. |
| **Node numbers** | Shows the node numbers in the preview (default on). For a model with more than 1000 nodes the numbers start off. |
| **Speed** | How fast the pattern moves (0 to 100, default 50). |

{% hint style="info" %}
**iPad:** the test window is under **Tools > Test Lights…**. See [Testing on the iPad](test.md#testing-on-the-ipad).
{% endhint %}

## Selecting What to Test

There are five tabs: **Outputs**, **Model Groups**, **Models**, **Pick on Model** and **Controllers**. Tick what you want to test. In a long list, type a part of the name in the filter box above it.

Right-click a list for more: select or deselect everything, only the highlighted rows, or a number of rows from the one you clicked down.

The **Outputs** tab lists your controllers, with the universes or channel range of each below it. Tick a controller or an output to test all the channels in it, or open it to choose single channels.

![The tabs of the Test Lights window with Outputs marked](<../../../.gitbook/assets/test-lights-tabs.png>)

To use the same selection again later, click **Save Selection...** on this tab and give it a name. **Load Selection...** brings it back.

![Naming a saved test](<../../../.gitbook/assets/test-lights-save-selection.png>)

The **Model Groups** tab lists your model groups. Tick one or more groups to test them, or open a group and tick single models in it.

![The Model Groups tab with one model ticked in each group](<../../../.gitbook/assets/test-lights-model-groups.png>)

The **Models** tab lists all your models. Tick a model, or open it with the arrow and tick single nodes.

![The Models tab with all the nodes of an arch ticked](<../../../.gitbook/assets/test-lights-models.png>)

On the **Pick on Model** tab you choose a model, then drag over nodes in the preview to add them to the test. Hold **Shift** while you drag to take nodes out again, or double-click a node to switch just that one. It is the quick way to test one part of a prop.

The **Controllers** tab lists the ports of each controller. Tick the ports for the tests on the **Controller** tab on the right. Right-click a controller and choose **Number** to light as many pixels on each port as the number of the port: one pixel on port 1, two on port 2, and so on. This shows which string is on which port. Right-click a single port to do this for that port only.

## Selecting How to Test

The tabs on the right hold the test patterns. Choose the tab that fits your lights, then a function.

### Standard

The **Standard** tab tests single channels. It is meant for AC lights. **Highlight Intensity** is the high value and **Background Intensity** the low one. Both go from 0 (off) to 255 (fully on). The highlight starts at 255 and the background at 0.

| Function | Description |
| --- | --- |
| **Off** | Sends nothing but off. |
| **Chase** | Lights one channel at a time, through all the ticked channels. |
| **Chase 1/3**, **Chase 1/4**, **Chase 1/5** | Lights one of every three, four or five channels and moves them along. |
| **Alternate** | Switches every other channel between highlight and background. |
| **Twinkle 5%**, **10%**, **25%**, **50%** | Lights that share of the channels at random. |
| **Shimmer** | Switches all the channels between highlight and background, twice as fast as the other patterns. |
| **Background Only** | Sets all the channels to the background intensity. |

![The Standard tab with Chase chosen](<../../../.gitbook/assets/test-lights-standard.png>)

### RGB

The **RGB** tab tests pixels and dumb RGB strings. The functions are the same as on the **Standard** tab, but each step is one pixel (three channels) instead of one channel.

**Background Color** and **Highlight Color** each have a **Red**, a **Green** and a **Blue** slider (0 to 255). The first slider always controls the first channel of the pixel, the second slider the second channel and the third slider the third. So the names are only right for lights with the RGB color order.

![The RGB tab with Chase chosen](<../../../.gitbook/assets/test-lights-rgb.png>)

### RGB Cycle

The **RGB Cycle** tab goes through the colors of pixels and dumb RGB strings.

| Function | Description |
| --- | --- |
| **Off** | Sends nothing but off. |
| **A-B-C** | Lights the first, then the second, then the third color of every pixel. For RGB lights that is red, green, blue. This is the pattern the first time you open the window. |
| **A-B-C-All** | The same, then all colors together. |
| **A-B-C-All-None** | The same, then all colors together, then all off. |
| **Mixed Colors** | Fades all the lights through many colors. |
| **R-G-B-W** | Lights the real red, green, blue and white, using the color order of each model. |
| **Tag every 50th node white @ 50%** | Tick this to light every 50th node white at half brightness, which helps to count long strings. It is only useful when you test a single model. |

![The RGB Cycle tab with A-B-C chosen](<../../../.gitbook/assets/test-lights-rgb-cycle.png>)

{% hint style="info" %}
Most tests ignore the color order of your models. They light every third channel: 1, 4, 7, 10 and so on for red, 2, 5, 8, 11 and so on for green, and all channels for white. You can use this to find the right color order of a string:

1. On the **Models** tab, open the model and tick only its first node.
2. On the **RGB** tab, choose **Background Only** and set all the background sliders to 0.
3. Move up only the **Red** slider and write down the color that you see. Move it back down.
4. Do the same with the **Green** slider, then with the **Blue** slider.

The three colors in this order are the color order of the light. For example, if you see green, then blue, then red, set the controller to GBR.
{% endhint %}

To use the color order of your models instead, choose **R-G-B-W**.

![The RGB Cycle tab with R-G-B-W marked](<../../../.gitbook/assets/test-lights-rgb-cycle-rgbw.png>)

It lights the colors as they are set in each model. If the model and the light agree, you see red, then green, then blue, and white on lights that have a white channel. If you see another order, the color order of the model does not match the light.

### Controller

The **Controller** tab tests the ports that you ticked on the **Controllers** tab on the left. For **Port Cycle**, the **Speed** slider works the other way around: a lower speed goes to the next port sooner.

| Function | Description |
| --- | --- |
| **Off** | Sends nothing but off. |
| **Port Cycle** | Lights one port after another, so that you can check which prop is on which port. Port 1 shows the first color of its pixels and the other ports the third, which is red and blue on RGB lights. |
| **10 Pixel Blocks** | Lights each string in blocks of 10 pixels in the three colors, which makes pixels easy to count. |

## Testing on the iPad

Open **Tools > Test Lights…** on the iPad. It works much like the desktop window, with these differences:

* Nothing is sent until you tap **Start Output**. Tap **Stop Output** to end the test.
* The tabs are **Models**, **Groups**, **Outputs** and **Controllers**. There is no **Pick on Model** tab.
* You choose the **Standard**, **RGB** or **RGB Cycle** pattern and the background and highlight on the **Models** tab. The **Groups** and **Outputs** tabs use what you last chose there.
* In **RGB Cycle**, the patterns are called **R-G-B**, **R-G-B-All** and **R-G-B-All-None** instead of A-B-C.
* The controller tests are called **Cycle Ports** and **Pixel Count Blocks**.
* **Suppress unused outputs** is the same as **Don't send data to unused outputs**, and **Mark every 50th pixel** the same as the 50th node tag.
* Saved selections are in the **Presets** menu. The desktop app and the iPad share them through the show folder.
* The iPad cannot test controllers on a USB or serial connection. Use a computer for those.
