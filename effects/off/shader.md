# Shader

![Icon](<../../.gitbook/assets/image (633).png>)

![Sequencer Grid](<../../.gitbook/assets/image (915).png>)

![Settings of the Shader effect with a shader loaded](<../../.gitbook/assets/effect-shader-settings.png>)

The Shader effect uses the graphics card of the computer to draw a picture from a small program, called a shader. Shaders are also used in video games to draw graphics. xLights uses shader files in the ISF format (.fs).

Click **Download** to find shaders that work, or **Select...** to use a file you already have. Many shaders have settings of their own, such as a speed, a size or a color. They appear below the other settings once the file is loaded, and are different for each shader.

Some shaders change the picture of the layers below instead of drawing their own. They need **Canvas** in the [Layer Blending](../../chapters/chapter-four-sequencer/layers/layer-blending.md) pane. xLights turns it on for you when you choose such a shader.

| Option/Settings | Description |
| --- | --- |
| **Select...** | Chooses a shader file. The button beside it clears the file. A preview is shown beside the buttons, and the file name below them. |
| **Download** | Opens the **Download a Shader** window. See below. |
| **Lead in frames** | Starts the shader this many frames into its animation, to skip a slow beginning (0 to 1000, default 0). Hidden if the shader doesn't move with time. |
| **Time Speed** | Speed of the shader. Positive for forward time, negative for backward time (-10 to 10, default 1.00). Has a value curve. |
| **Offset X**, **Offset Y** | Moves the picture (-100 to 100, default 0). Only for shaders that can be moved. Both have a value curve. |
| **Zoom** | Positive values zoom in, negative values zoom out (-100 to 100, default 0). Only for shaders that can be moved. Has a value curve. |

When you choose another shader, these settings go back to their defaults.

## Download a shader

1. Click **Download**.
2. Type in the search box to shorten the list, and click a shader to see its preview and rating.
3. Click **Download**. xLights saves the file in the **Shaders** folder of your show folder and uses it in the effect.

If you already have a different version of that file, xLights asks whether to replace it or to use your file.

The window also has links to websites with more shaders.

{% hint style="info" %}
**iPad:** There is no **Download** button. Choose a shader file that you already have, for example one that you downloaded on the desktop and that is in your show folder. If the shader changes the layers below, turn on **Canvas** in the layer blending settings yourself.
{% endhint %}

{% hint style="warning" %}
If the model shows only one color, the shader can't be drawn:

* **Red**: no shader file is chosen, or the file can't be found or loaded.
* **Yellow**: the shader doesn't compile. The file has an error or isn't in a format that xLights knows.
* **Cyan (light blue)**: the graphics card or its driver doesn't support what the shader needs. Update the graphics driver. This happens only on Windows and Linux.
{% endhint %}

## Graphics on each system

* **Mac and iPad:** Shaders use Metal, which is part of the system. There is nothing to install.
* **Windows and Linux:** Shaders use Vulkan if the graphics driver has it, and OpenGL otherwise. Keep the driver up to date.

If a shader looks wrong on a desktop computer, turn off **GPU Rendering** in [Preferences > Other](../../chapters/chapter-five-menus/file/settings/other.md) and render again. Shaders then use OpenGL.
