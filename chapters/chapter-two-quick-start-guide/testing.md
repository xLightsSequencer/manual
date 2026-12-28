# Testing

## Testing

If you have a set of lights connected to your controller, you can test them directly via xLights.

To ensure that the controller channels and output settings match xLights, an upload to the controller must be performed. To do this, switch to the **Layout** tab, select the **Controllers** page of the list on the left and highlight the controller to test.

![The Controllers page with Main Controller selected](<../../.gitbook/assets/quickstart-controllers-selected.png>)

Click **Upload Output** to configure the controller. For most controllers this sends the inputs and the outputs in one go. The button is grayed out if xLights cannot upload to this type of controller. If xLights finds a problem on an FPP controller, such as pixel types that do not work together, it asks whether to go on.

![The buttons Visualise, Upload Output and Open with the status light](<../../.gitbook/assets/quickstart-controllers-buttons-upload.png>)

{% hint style="info" %}
If you also see an **Upload Input** button, click that one first. It is there when **Link Controller Upload** in the [Other](../chapter-five-menus/file/settings/other.md) preferences is set to **None**.
{% endhint %}

If successful, an "Output Upload Complete" message will appear in the bottom left status bar.

![The status bar with the text Falcon Output Upload Complete](<../../.gitbook/assets/image (815).png>)

Then select the **Test** option from the **Tools** menu.

![The Tools menu with Test highlighted](<../../.gitbook/assets/quickstart-menu-tools-test.png>)

You will be presented with a screen that shows the controllers and all their channels.

![The Test Lights window with the Outputs tab, a selected controller and Background Only](<../../.gitbook/assets/quickstart-test-lights-outputs.png>)

You can select the channels you want to test, or in this case select the controller, which then selects all its channels.

**Output to lights** is on when the window opens. Leave it ticked. (It is off in these pictures, so they show "Testing 0 channels".)

Select the test function (example **Background Only**) and use the sliders to increase the intensity.

To test by model instead, use the other tabs across the top:

![The tabs Outputs, Model Groups, Models, Pick on Model and Controllers](<../../.gitbook/assets/quickstart-test-lights-tabs.png>)

* **Model Groups** and **Models** list your groups and models.
* **Pick on Model** lets you pick lights on a picture of a model.
* **Controllers** lists your controllers, to test their ports.

![The Test Lights window with Arch 1 ticked on the Models tab and the function A-B-C](<../../.gitbook/assets/quickstart-test-lights-models.png>)

The tabs on the right have the test functions:

| Tab | Use it for |
| --- | --- |
| **Standard** | Any lights: chase, twinkle, shimmer or steady at the intensity you set |
| **RGB** | The same tests in a color of your choice |
| **RGB Cycle** | Checking the color order of RGB lights. **A-B-C** should show red, green and blue |
| **Controller** | Finding ports: **Port Cycle** and **10 Pixel Blocks** |

**Speed** sets how fast the test runs. **Save Selection...** and **Load Selection...** keep a set of channels for the next time.

{% hint style="info" %}
**iPad:** To upload, choose **Tools > Edit Layout…**, select **Controllers**, touch and hold the controller and tap **Upload**. This works only for controllers with a green shield, such as FPP and WLED. For others, such as the Falcon in this example, upload from a computer. To test, choose **Tools > Test Lights…**. The iPad tests controllers on the network, but not serial or USB ones.
{% endhint %}

See the **Tools > Test** section for more information.

{% content-ref url="../chapter-five-menus/tools/test.md" %}
[test.md](../chapter-five-menus/tools/test.md)
{% endcontent-ref %}
