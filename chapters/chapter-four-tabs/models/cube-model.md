# Cube Model

### Cube Model

![A Cube model of 5 x 5 x 5 nodes in the 3D Layout preview](<../../../.gitbook/assets/layout-cube-preview.png>)

The Cube model is a 3D model that is used to model objects like Pixel/Peace Stakes, Boxes, or Grids. While the model is 3D, xLights renders the effects in 2D. How the flat effect is laid over the cube depends on the render style of the effect, see [Render Styles](#render-styles) below.

To add a cube, click the **Cube** button above the preview on the Layout tab, then drag in the preview. **Esc** cancels. A new cube is 5 x 5 x 5 nodes. Turn on **3D** on the Layout tab to see it in 3D.

{% hint style="info" %}
**iPad:** open **Tools > Edit Layout...**, tap the **+** button, choose **Cube** and tap where the model goes. The settings are the same.
{% endhint %}

| Options/Settings | Description |
| --- | --- |
| Shape | Choose **Cube** to lay the nodes out in a rectangular box, or **Cylinder** to wrap the layers into a round tube. See below. |
| Starting Location | The corner where the pixel string wiring starts: **Front** or **Back**, **Bottom** or **Top**, **Left** or **Right**. The default is **Front Bottom Left**. |
| Direction | Direction of the wiring and how it "snakes" through the nodes. **Horizontal** proceeds left and right based on the front perspective. **Vertical** will go up and down. **Stacked** will wire each layer then move to the next layer. Each can be **Left/Right** or **Front/Back**. The default is **Horizontal Left/Right**. See below for examples. |
| Strand Style | <p><strong>Zig Zag</strong> - Wiring winds back and forth.</p><p><strong>No Zig Zag</strong> - Wiring follows the direction and starts back at the beginning of the next line.</p><p><strong>Alternate Pixel</strong> (spelled "Aternate Pixel" in xLights) - Wiring 'jumps' over every other node and then winds back through the nodes it skipped.</p> |
| Layers All Start in Same Place | All the wiring for each layer will start in the same location. |
| Width | Width of the cube in nodes (1 to 100, default 5). **Circumference** for a cylinder. |
| Height | Height of the cube in nodes (1 to 100, default 5). |
| Depth | Depth of the cube in nodes (1 to 100, default 5). **Layers** for a cylinder. |
| Row Offset | (Cube shape only) Shifts every other layer half a node in the **Positive** or **Negative** direction, or **None** to keep the layers aligned (default). Useful for staggered/brick style layouts. |
| Hollow % | (Cylinder shape only) Size of the empty space in the middle (0 to 99, default 0). |
| # Strings | Number of physical strings of pixels or lights (1 to 1000, default 1). |

The rows below **# Strings** are the same for every model. See [Model Settings](model-attribute/README.md). A cube has one **Start Channel** for the whole model. Its strings can't be given start channels of their own.

### Shape

The **Shape** option controls how the layers of nodes are arranged.

* **Cube** - the layers are stacked as a rectangular box using the Width, Height and Depth values. A **Row Offset** option is available to stagger alternate layers.
* **Cylinder** - the layers are wrapped into a round tube. When Cylinder is selected the **Width** field becomes **Circumference** (the number of nodes around the tube), **Depth** becomes **Layers** (how many tubes sit inside each other, from the outside in), and a **Hollow %** value sets the inner hollow radius as a percentage of the outer radius (0 = the layers reach the center, 99 = thin shell).

### Render Styles

Set the **Render Style** of an effect in the sequencer (see [Layer Settings](../../chapter-four-sequencer/layers/layer-settings.md)). In these names X runs from left to right, Y from bottom to top and Z from front to back.

| Render Style | What it does |
| --- | --- |
| **Default** | The same as **Stacked Z Horizontally**: the layers from front to back lie next to each other. |
| **Per Preview**, **Single Line**, **As Pixel** | Work as for other models. |
| **Stacked X**, **Y** or **Z Horizontally** | Cuts the cube into slices along that direction and puts them next to each other. The effect moves on from slice to slice. |
| **Stacked X**, **Y** or **Z Vertically** | The same, with the slices on top of each other. |
| **Overlaid X**, **Y** or **Z** | Every slice shows the same picture. Overlaid Z shows the effect to somebody in front of the cube, all the way through it. |
| **Unique X and Y X**, **Y** or **Z** | Puts the slices corner to corner, so that no two of them share a row or a column of the effect. |
| **Left**, **Right**, **Front**, **Top**, **Back** and **Bottom Side** | Shows the effect on that side only. |

### Wiring View and Export

Right-click the cube on the Layout tab. **Wiring View** shows the order of the nodes. For a cube it opens in 3D: drag to turn the drawing. Untick **3D (drag to rotate)** for a flat drawing. **Export as 3D Custom xLights Model** saves the cube as a custom model, and **Export xLights Model** saves it as a cube.

{% hint style="info" %}
**iPad:** **Wiring View** is in the **Model Data** section of the model's settings. It shows the front or the rear, with pinch to zoom, but not 3D. To export the cube, touch and hold it in the model list and choose **Export as .xmodel...**.
{% endhint %}

### Strand Style <a href="#stand-style" id="stand-style"></a>

{% tabs %}
{% tab title="Zig Zag" %}
![Order of the nodes with Zig Zag](<../../../.gitbook/assets/image (17).png>)
{% endtab %}

{% tab title="No Zig Zag" %}
![Order of the nodes with No Zig Zag](<../../../.gitbook/assets/image (25).png>)
{% endtab %}

{% tab title="Alternate Pixel" %}
![Order of the nodes with Alternate Pixel](<../../../.gitbook/assets/image (14).png>)
{% endtab %}
{% endtabs %}

### Layers All Start in Same Place

![Node order of a cube in which every layer starts at the bottom left](<../../../.gitbook/assets/image (62).png>)

All the wiring for each layer will start in the same location. Bottom Left in the example above.

### Example Configurations

#### 3W x 3H x 3D, Front Bottom Left, Horizontal Left/Right, ZigZag

![Node order for Horizontal Left/Right](../../../.gitbook/assets/2022-08-01_23h15_41.png)

#### 3W x 3H x 3D, Front Bottom Left, Vertical Left/Right, ZigZag

![Node order for Vertical Left/Right](../../../.gitbook/assets/2022-08-01_23h14_26.png)

#### 3W x 3H x 3D, Front Bottom Left, Horizontal Front/Back, ZigZag

![Node order for Horizontal Front/Back](<../../../.gitbook/assets/image (54).png>)

#### 3W x 3H x 3D, Front Bottom Left, Stacked Left/Right, ZigZag

![Node order for Stacked Left/Right](<../../../.gitbook/assets/image (51).png>)
