# Tree Model

### **Tree Model**

![Mega tree model over a photo of a yard](../../../.gitbook/assets/base64fa663a572ecc165b.png)

Use a Tree for a mega tree, a flat tree on a wall or any other cone of strings. Click the **Tree** button on the Layout tab and drag in the preview to draw one. A new tree is Round, with 16 strings of 50 nodes.

{% hint style="info" %}
**iPad:** in **Tools > Edit Layout...**, tap the **+** button, choose **Tree** and tap where it should go. The settings are the same; **Strand Direction** is the last one in the list. See [Layout Editor on the iPad](../../chapter-seven-ipad/layout-editor.md).
{% endhint %}

### Type

The type of tree can either be Round, Flat, or Ribbon.

A Round Tree is a "classic" tree with a round style base.

<figure><img src="../../../.gitbook/assets/image (8).png" alt="Round tree"><figcaption></figcaption></figure>

A Flat Tree will have a flat base and is intended for trees against a wall.

<figure><img src="../../../.gitbook/assets/image (13).png" alt="Flat tree"><figcaption></figcaption></figure>

A Ribbon Tree is the same as a flat tree but the top is tapered to a single point.

<figure><img src="../../../.gitbook/assets/image (56).png" alt="Ribbon tree"><figcaption></figcaption></figure>

Flat and Ribbon Trees are always 180 degrees. **Degrees**, **Rotation**, **Spiral Wraps**, **Bottom/Top Ratio** and **Perspective** can only be changed for a Round Tree.

### Degrees

The Degrees attribute indicates whether the tree is a full (360), half (180) or three quarters (270) tree or any other value (1 to 360, default 360). This property is only available for Round Trees.

### Rotation

Turns a Round Tree around its center, in degrees (-360 to 360, default 3). Use it to put the first strand where it is on your real tree. The small default keeps the strands at the back from hiding exactly behind the ones in front.

### # Strings

The # of Strings corresponds to the physical number of strings for that model (1 to 10000, default 16). Typically an arch or a candy cane will have one string, but models such as a mega tree or a matrix will have many strings. This should match the number of controller ports you plan to use.

### Nodes/String or Lights/String

The Nodes per String or Lights per String represents the physical number of light nodes, bulbs or pixels in each string of lights (1 to 10000, default 50). It is called Lights/String for dumb strings (the whole string is one color). An 8 string tree with 100 Nodes per String would have 800 total lights.

### Strands/String

The Strands per String represents the number of strands each string of lights is folded into (1 to 2500, default 1). If the string of lights will go up once and terminate, the Strands per String is 1. If the string will go up once and return to the bottom the Strands per String is 2. The box turns red when the number doesn't divide evenly into Nodes/String.

### Spiral Wraps

The Spiral Wraps attribute defines how many times a strand is wrapped around the tree (-200 to 200, default 0). 1.0=one full wrap, 2.5 = 2 1/2 wraps from bottom to top. A negative number wraps the other way. For a spiral tree the # of Strings can be set to 1 and then this can be used to "Spiral Wrap" the tree.

### Bottom/Top Ratio

The Bottom/Top Ratio determines the angle of the tree strands (-50 to 50, default 6). A ratio of 6 will have a bottom 6 times larger than the top. A ratio of 1 will create a straight vertical cylinder. This can be used to adjust the cone shape of the tree. A negative ratio puts the wide end at the top.

### Perspective

Perspective sets how far a Round Tree is tipped in the 2D preview, so that you can see around the base (0 to 10, default 2). With 0 you look at the tree straight from the side. It does not change the 3D view.

### Alternate Nodes

Alternate Nodes will "hop" every other node down and back to have the string start and stop at the same location. It can't be used together with Don't Zig Zag: while one is on, the other is not available.

### Don't Zig Zag

When enabled, all strands will start at the bottom and end at the top or start at left and end at the right. The strands normally "fold" or zigzag at the top and/or bottom.

### Strand Direction

Strand direction defines the direction of the pixel/light strands. Vertical (the default and most common) is normally used for trees and Horizontal can be used for Tunnels.

### Starting Location

The Starting Location is used to define where the first node starts in a multidimensional model (i.e. a matrix or mega tree). Set it to Bottom Left (the default) or Top Left if the strings run from left to right, or to Bottom Right or Top Right if they run from right to left.

In this example, a 360 degree Mega Tree has 15 strings of 50 pixels on each string, with 2 Strands per String. This will "fold" the strings once causing the tree to be 30 strands wide and have strands of 25 pixels long.

<figure><img src="../../../.gitbook/assets/layout-tree-settings.png" alt="Property list of a Round 360 degree Tree with 15 strings, 50 nodes per string and 2 strands per string"><figcaption></figcaption></figure>

Each string starts from the bottom, goes up to the top of the tree and loops back down. So half the number of physical strings are required.

The first node is at the bottom of the tree. On a 360 degree tree, with Rotation close to 0, the first strand is at the back.

The rows below these are the same for all models. See [Model Settings](model-attribute/README.md).
