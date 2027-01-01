# Arches Model

## Arches Model

To add arches, click the **Arches** button above the preview on the Layout tab, then drag in the preview. **Esc** cancels.

{% hint style="info" %}
**iPad:** open **Tools > Edit Layout...**, tap the **+** button, choose **Arches** and tap where the model goes. The settings are the same, except that the size of each layer is set in the **Layer Sizes** editor.
{% endhint %}

The ‘# Arches’ value can be set to the number of arches that the model represents (normally one). Similarly you can set the nodes per arch and lights per node (normally 1). The Arc Degrees determines the portion of a circle's circumference the arches use. 180 degrees means the arch is half the circumference of a circle and 90 would be one fourth of the circumference of a circle. The Arch Tilt will tilt the arches "hops" left or right. This is useful for arches on an incline.

![Two arches selected in the Layout preview, with the green start handle on the left](<../../../.gitbook/assets/layout-arches-preview.png>)

![Settings of an Arches model with 2 arches, 25 nodes per arch and 3 lights per node](<../../../.gitbook/assets/layout-arches-settings.png>)

The example above will contain two arches of 25 pixels each, for a total of 50 pixels. Each pixel contains 3 LEDs so there are 3 lights per node.

### Layered Arch

![A layered arch with four concentric layers in the Layout preview](<../../../.gitbook/assets/layout-arches-layered-preview.png>)

With **Layered Arches** enabled, one arch with several layers is created. **# Arches** is set to 1, and the rows for it and for the gap between arches disappear. The **Layers** value is the number of concentric arches in the model. With more than one layer, each layer gets its own node count. When you change a layer, xLights sets **Nodes** to the sum of all the layers, so you don't have to add them up yourself. 'Hollow %' will set the space "under" the arch.

![Layered Arches settings with 100 nodes in 4 layers of 25 and Hollow % at 70](<../../../.gitbook/assets/layout-arches-layered-settings.png>)

## Model Settings

A new Arches model has one arch of 50 nodes.

| **Options/Setting** | **Description** |
| --- | --- |
| **Layered Arches** | When enabled, builds one multi-layered (concentric) arch instead of one or more single arches. Turning it on sets **# Arches** to 1 and swaps the single-arch rows below for the layered ones. |
| **# Arches** | (Single arches) Number of separate arches the model represents (1 to 100, default 1). |
| **Nodes Per Arch** | (Single arches) Number of nodes along each arch (1 to 1000, default 50). |
| **Nodes** | (Layered) Total number of nodes in the layered arch (1 to 10000). Set for you when you change the layers. |
| **Layers** | (Layered) Number of concentric arch layers (1 to 100). With more than one layer, a node count is shown for each: **Inside**, **Layer 2**, **Layer 3** and so on, and **Outside** (1 to 1000 each). |
| **Hollow %** | (Layered) The empty space "under" the arch as a percentage (0 to 95, default 70). |
| **Zig-Zag Layers** | (Layered) When enabled, the wiring turns around at the end of each layer and comes back along the next. When disabled, every layer starts at the same side. On by default. |
| **Lights Per Node** | Number of individual lights/LEDs per node (1 to 250, default 1). |
| **Arc Degrees** | Portion of a circle's circumference the arch spans. 180 = a half circle, 90 = a quarter circle (1 to 180, default 180). |
| **Arch Tilt** | Tilts the arch "hops" left or right, useful for arches on an incline (-180 to 180, default 0). |
| **Gap Between Arches** | (Single arches) Spacing inserted between each arch (0 to 500, default 0). |
| **Starting Location** | Where the wiring starts: **Green Square** or **Blue Square**, the handles at the two ends of the model. A layered arch has **Green Square Inside**, **Green Square Outside**, **Blue Square Inside** and **Blue Square Outside**, to say whether the first node is on the inner or the outer layer. |

The rows below **Starting Location** are the same for every model. See [Model Settings](model-attribute/README.md).
