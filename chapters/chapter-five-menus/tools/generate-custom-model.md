# Generate Custom Model

### Generate Custom Model

Generate Custom Model makes an xLights custom model from your real prop. It finds the lights with a camera, so you do not have to measure or draw them.

Set up your controller first. You need to know the first channel of the prop and how many nodes or channels it has.

Select **Tools > Generate Custom Model**.

![Tools menu with Generate Custom Model highlighted](<../../../.gitbook/assets/tools-menu-generate-custom-model.png>)

### Choosing how to build the model

xLights first asks how you want to build the model.

| Choice | When to use it |
| --- | --- |
| **From a video or photo** | You record the prop with any camera and open the file in xLights (default). It also handles a photo of lights that are simply on. |
| **Scan with a camera** | A camera is connected to the computer and the lights are on an FPP. xLights flashes the lights, watches them and builds a new model. |
| **Scan with a network camera** | The same with a camera on your network. |
| **Map a model you already have** | The model exists in your layout, but you want its nodes where they really are. |

Choose one and click **Next**.

{% tabs %}
{% tab title="Windows" %}
All four choices work. If no camera is connected, **Scan with a camera** and **Map a model you already have** are gray.
{% endtab %}

{% tab title="Mac" %}
All four choices work. The camera list has the built-in camera and connected cameras, and an iPhone that macOS offers as a camera. macOS asks for permission the first time xLights uses a camera.
{% endtab %}

{% tab title="iPad" %}
Generate Custom Model is not on the iPad, but the iPad can scan lights with its own camera. In the Layout Editor, use **Add Model > Map from lights…**. Connect to an FPP, choose the ports, aim the camera and scan. Then check the result and save it as a Custom Model or a MultiPoint Model.
{% endtab %}

{% tab title="Linux" %}
All four choices work if the camera libraries are installed. If they are missing, xLights says which packages to install and opens the video and photo window instead.
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Take the video or photo, or scan, in front of a plain dark background. There should not be much bright light, or the bulbs do not stand out. It should not be completely dark either, or each bulb becomes a big glowing spot.
{% endhint %}

### Scanning with a camera

The lights must be connected to an FPP that this computer can reach over the network. The scan controls the lights through it, and xLights pauses its own output meanwhile.

1. Put the camera where it sees all the lights and does not move.
2. Choose **Scan with a camera** and select the **Camera**. Click **Next**.
3. In the scan window, connect to your FPP and follow the steps. xLights flashes the lights and finds each one.
4. To keep a copy of the model, click **Save to File…** in the scan window.
5. When the scan is done, xLights goes to the Layout tab. Click in the layout to place the new model.

**Scan with a network camera** works the same way, with a camera that offers an RTSP video stream.

| Setting | Description |
| --- | --- |
| **Camera** | **Enter the address**, or one of the cameras that **Find Cameras** found. |
| **Find Cameras** | Looks for ONVIF cameras on your network and adds them to the **Camera** list. |
| **Address** | The address of the video stream, for example `rtsp://192.168.1.20:554/stream1`. The manual of the camera has the right one. |
| **Username**, **Password** | The login of the camera, if it has one. |

Set the camera to a fixed exposure before you scan. A camera that keeps adjusting its brightness makes the lights hard to find.

### Mapping a model you already have

Choose **Map a model you already have** when the nodes of a model are in the wrong places, for example in a tree wrapped by hand.

1. Choose the **Camera** and the **Model**.
2. Click **Light All (aim camera)** and aim the camera so that it sees every light. Do not move it after this.
3. Set the **Brightness** (1 to 255, default 200), or click **Set Automatically**. Bulbs should be small clear dots.
4. Click **Start Mapping**. xLights lights one node after another. You can use **Pause** and **Stop**.
5. Look at the node list. Each node is **Found**, **Missing**, **Manual** or **Guessed**.
6. Fix the missing ones. **Retry All Missing** tries them again and **Retry Selected Nodes** tries only the ones you selected. You can also select a node and click its place in the picture, or drag a dot to move it. **Guess Missing** places the rest between their neighbors.
7. Click **Finish...**. For a custom model you can update the model itself or save a new `.xmodel` file. For every other kind of model you save an `.xmodel` file, which you import on the Layout tab.

Scroll to zoom the picture and drag with the right mouse button to move it. If the camera moved, click **Clear Mapping** and start again.

### Using a video or photo

There are three kinds of props you can use this for:

1. A static prop, such as a wireframe reindeer, where all the lights go on and off together. A photo is enough.
2. A pixel prop, where each node has three channels.
3. A single channel prop, such as a singing face, where one channel lights several bulbs. Turn on all its channels and take a photo, as for a static prop. xLights finds the bulbs, but not which channel each one belongs to. If each channel lights only one spot, you can record a video instead and [mark the bulbs by hand](generate-custom-model.md#marking-the-bulbs-by-hand).

For a pixel prop you record a video while xLights plays a test pattern. Use the **Prepare** tab for that. For a photo, skip to the [static example](generate-custom-model.md#static-channel-example).

#### Recording the test pattern

![The Prepare tab](<../../../.gitbook/assets/generate-custom-model-prepare.png>)

| Option | Description |
| --- | --- |
| **Type** | **Nodes, found automatically** for pixels (default). **Nodes, marked by hand** for pixels when you want to click each bulb yourself. **Single channel, marked by hand** for lights that use one channel each. It lights the channels one at a time. |
| **Number of nodes or channels** | How many pixels the prop has (default 100). |
| **Start channel** | The start channel of the model (default 1). |
| **Intensity** | How bright the lights are (1 to 255, default 10). It starts low on purpose, because bright bulbs flare in a video. Leave it there unless the video is too dark. |

Place the camera so that it is steady and sees all the lights. Click **Run Capture Pattern**. The message "Point the camera at the lights and start recording. Click OK to run the test pattern." appears.

Start recording, then click **OK**. The pattern must start within the first 30 seconds of the video. xLights flashes all the lights twice. With **Nodes, found automatically** all the bulbs then change between red, green and blue a few times, and this tells xLights which bulb is which. With the two types that are marked by hand, the bulbs light one after another. When the message "The test pattern is finished. Stop recording." appears, stop recording.

Copy the video from the camera to your computer.

#### Static Channel example

Turn the lights on and take a photo. Copy it to your computer and open the **Process** tab.

Choose **Static lights (from a photo)** and click **Next**.

![The Model Type page](<../../../.gitbook/assets/generate-custom-model-model-type.png>)

Click **Browse...**, select the photo and click **Next**.

![The Choose Media page with a photo of a lit snowman](<../../../.gitbook/assets/generate-custom-model-choose-media-photo.png>)

The **Bulbs** page marks each bulb that was found with a red circle.

![The Bulbs page with three areas of missing bulbs marked](<../../../.gitbook/assets/generate-custom-model-bulbs-photo.png>)

In this picture there are three areas where bulbs were missed. The yellow boxes were added for this manual. Move **Sensitivity** to the left to find more bulbs. The text at the bottom of the window shows how big the model is.

If bulbs that belong together are found twice, or the model gets too big, raise **Minimum separation**.

Click **Next** to see the model.

![The Custom Model page with the finished snowman](<../../../.gitbook/assets/generate-custom-model-grid-photo.png>)

{% hint style="info" %}
Use the **-** and **+** buttons to zoom out and in.
{% endhint %}

Click **Save** to save the custom model as an `.xmodel` file.

Then click **Import Custom** on the toolbar of the Layout tab, draw a box in the layout where the model should go, and choose the file.

![The Import Custom button on the Layout tab](<../../../.gitbook/assets/layout-import-custom-button.png>)

#### Pixel Node example

Record the test pattern as described above, with the type **Nodes, found automatically**, and copy the video to your computer.

On the **Process** tab choose **Nodes, found automatically** and click **Next**.

Select the video and set these options, then click **Next**.

| Option | Description |
| --- | --- |
| **Number of nodes or channels** | The same number as on the **Prepare** tab (default 100). |
| **Video is steady** | Lets xLights filter out the background, which gives a better result (default on). Untick it if the camera moved. More wrong bulbs may be found then. |
| **Preview video during scan (slower)** | Shows the video while xLights reads it (default off). |

![The Choose Media page with a video](<../../../.gitbook/assets/generate-custom-model-choose-media-video.png>)

xLights looks for the start of the test pattern and shows the frame it found. All your bulbs should be on in it. If they are not, go back and choose another video.

![The Start Frame page](<../../../.gitbook/assets/generate-custom-model-start-frame.png>)

If the start is not found, a message tells you. Check that the camera was steady, that it saw all the lights and that the pattern started within the first 30 seconds, then record again.

Click **Next** to go on to the **Bulbs** page. Red circles mark the bulbs that were found, and lines join them in node order.

![The Bulbs page after reading the video](<../../../.gitbook/assets/generate-custom-model-bulbs-video.png>)

Change the settings if bulbs are missing or if there are too many. **Restore Defaults** puts them all back.

| Setting | Description |
| --- | --- |
| **Sensitivity** | Move it left if bulbs are missing and right if too many are found (0 to 255, default 100). |
| **Minimum separation** | How far apart two bulbs must be (0 to 200, default 20). For photos only. |
| **Model scale** | Size of the finished model (1 to 100, default 100). |
| **Guess location of missing nodes** | Places nodes that were not found in a line between the nodes before and after them (default on). For videos only. |
| **Advanced controls** | Shows the settings below (default off). |
| **Blur** | Smooths the picture, which helps with dark spots inside a bulb (1 to 5, default 1). |
| **Despeckle** | Removes small specks (0 to 5, default 0). |
| **Contrast** | Makes the bulbs stand out more (-20 to 255, default 0). |
| **Gamma** | Changes the brightness of the darker parts (1.0 to 6.0, default 1.0). |
| **Saturation** | Ignores light with little color (0 to 100, default 20 for nodes found automatically, otherwise 0). |

The text at the bottom shows the highest node number that was found and the size of the model. To see how many nodes xLights really found, untick **Guess location of missing nodes** and look for gaps in the picture.

In the picture above, some bulbs at the right and at the bottom are in the wrong place, because reflections on the floor and at the right pull them away. The next picture shows the same with a lower **Sensitivity**. The two yellow boxes, added for this manual, mark the wrong bulbs.

![The Bulbs page with bulbs in the wrong place because of reflections](<../../../.gitbook/assets/generate-custom-model-bulbs-video-stray.png>)

To get rid of them, drag the edges of the picture inward until the reflections are outside. Double-click the picture to undo the trim. Moving **Sensitivity** to the right also helps.

![The same picture with the right and bottom edges trimmed](<../../../.gitbook/assets/generate-custom-model-bulbs-video-trimmed.png>)

The red boxes, also added for this manual, mark the parts that were cut off.

Click **Next** to see the model.

{% hint style="info" %}
Use the **-** and **+** buttons to zoom out and in.
{% endhint %}

![The Custom Model page with the finished star](<../../../.gitbook/assets/generate-custom-model-grid-video.png>)

Click **Save** to save the custom model as an `.xmodel` file. Then import it on the Layout tab with **Import Custom**, as in the example above.

#### Marking the bulbs by hand

Use this when xLights cannot find the bulbs on its own. Record the pattern with the type **Nodes, marked by hand**, or **Single channel, marked by hand** for lights that use one channel each. For both, choose **Nodes, marked by hand** on the **Process** tab.

On the **By Hand** page, click the lit bulb in the picture. The video moves on to the next bulb. If no bulb is lit, or the wrong one, use **Skip Back** and **Skip Forward**. **Undo Last Bulb** takes back your last click. Click **Next** when you have marked all the bulbs, then save the model.

{% hint style="info" %}
If you close the window before you save, xLights asks first. **Keep Working** takes you back and **Discard** throws the bulbs away.
{% endhint %}
