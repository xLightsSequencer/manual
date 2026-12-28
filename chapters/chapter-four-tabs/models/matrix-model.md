# Matrix Model

### **Matrix Model**

To add a matrix, click the **Matrix** button above the preview on the Layout tab, then drag in the preview. **Esc** cancels.

{% hint style="info" %}
**iPad:** open **Tools > Edit Layout...**, tap the **+** button, choose **Matrix** and tap where the model goes. The settings are the same. **Low Definition Factor** is called **Low Def Factor** there and is in the **Model** section.
{% endhint %}

![A horizontal matrix of 16 rows of 50 nodes in the Layout preview](<../../../.gitbook/assets/layout-matrix-preview.png>)

The direction can be defined as horizontal (the most common) or vertical. The ‘# Strings’ refers to the number of physical strings, which is normally the number of controller connections of the matrix. The Nodes/String refers to the number of nodes in each string. The 'Strands/String' is the number of rows (horizontal) or columns (vertical) that each string is folded into. With AC lights ‘# Strings’ is the number of channels and Lights/String is the number of lights per string.

The starting location indicates where the matrix is connected to the controller (or where channel 1 of the matrix is).

<figure><img src="../../../.gitbook/assets/layout-matrix-settings.png" alt="Settings of a horizontal matrix with 16 strings of 50 nodes and 1 strand per string"><figcaption></figcaption></figure>

Above is an example of a horizontal matrix with 16 rows and 50 pixels per row.

<figure><img src="../../../.gitbook/assets/image (2) (1).png" alt="Node Layout of the matrix: 16 rows of 50 nodes"><figcaption></figcaption></figure>

If the **Strands/String** is set to '2' it will add a zigzag and there will be 32 rows with 25 pixels per row.

<figure><img src="../../../.gitbook/assets/image (4) (1).png" alt="Matrix settings with Strands/String set to 2"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (3) (1) (1).png" alt="Node Layout with 2 strands per string: 32 rows of 25 nodes, each second row running back"><figcaption></figcaption></figure>

**Alternate Nodes** will "hop" every other node down and back to have the string start and stop at the same location.

<figure><img src="../../../.gitbook/assets/image (5) (1).png" alt="Node Layout with Alternate Nodes: the string goes out on every other node and comes back on the ones in between"><figcaption></figcaption></figure>

### Don't Zig Zag

When enabled, all strands run in the same direction, for example each one from the bottom to the top or each one from left to right. The strands normally "fold" or zigzag at the ends.

## Model Settings

A new matrix is horizontal, with 16 strings of 50 nodes, starting at the top left.

| **Options/Setting** | **Description** |
| --- | --- |
| **Direction** | Orientation of the matrix: **Horizontal** (default, the most common) or **Vertical**. |
| **Alternate Nodes** | "Hops" every other node down and back so the string starts and stops at the same location. Disabled when **Don't Zig Zag** is enabled. |
| **Don't Zig Zag** | When enabled, every strand runs in the same direction instead of folding/zigzagging at the ends. Disabled when **Alternate Nodes** is enabled. |
| **# Strings** | Number of physical strings, normally one per controller port (1 to 10000, default 16). |
| **Nodes/String** | Number of nodes in each string (1 to 10000, default 50). Shown as **Lights/String** when the whole string is one color or one node. |
| **Strands/String** | The number of rows (columns for a vertical matrix) per string (1 to 2500, default 1). Setting it to 2, for example, folds each string into two rows. It must divide evenly into **Nodes/String**. If it doesn't, the row turns red, some nodes are left out, and **Tools > Check Sequence** reports an error. |
| **Starting Location** | Where channel 1 of the matrix connects to the controller: **Top Left** (default), **Top Right**, **Bottom Left**, or **Bottom Right**. |
| **Low Definition Factor** | Renders the matrix at this percentage of its size to save time and memory (1 to 100, default 100 = full size). See below. Not shown when the whole string is one color or one node. |

The rows below these are the same for every model. See [Model Settings](model-attribute/README.md).

### Low Definition Factor

This is for very large matrices, such as P5 or P10 panel walls. Effects on the matrix then look blockier, but render faster. The factor does nothing until you also turn on [Low Definition Render](../../chapter-five-menus/file/settings/sequences.md):

{% tabs %}
{% tab title="Windows" %}

**File > Preferences**, **Sequences** page.

{% endtab %}

{% tab title="Mac" %}

The **Preferences** (or **Settings**) entry in the **xLights** menu, **Sequences** page.

{% endtab %}

{% tab title="iPad" %}

**Settings > Rendering**. See [Show Folder and Settings](../../chapter-seven-ipad/show-folder-and-settings.md).

{% endtab %}

{% tab title="Linux" %}

**File > Preferences**, **Sequences** page.

{% endtab %}
{% endtabs %}

### Correct Aspect Ratio

Right-click a matrix on the Layout tab and choose **Correct Aspect Ratio** to resize it so that the nodes are spaced equally in both directions. The model must be unlocked. This command is not on the iPad.
