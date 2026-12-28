# Icicles Model

### **Icicles Model**

To add icicles, click the **Icicles** button above the preview on the Layout tab, then drag in the preview. **Esc** cancels.

{% hint style="info" %}
**iPad:** open **Tools > Edit Layout...**, tap the **+** button, choose **Icicles** and tap where the model goes. The settings are the same.
{% endhint %}

![Icicles in the Layout preview, with a green and a blue handle at the ends and a blue handle below](<../../../.gitbook/assets/layout-icicles-preview.png>)

The # of Strings would normally be 1.

The Nodes per String or Lights per String represents the physical number of light nodes, bulbs or pixels.

You can drag the green or top blue handle to hang the icicles at an angle, for example along a gable. Then drag the lower blue handle sideways until the drops hang straight down again.

The drop pattern indicates how the pixels are arranged on each drop and how many.

![Icicles settings with 1 string, 80 nodes per string and the drop pattern 3,4,5,4](<../../../.gitbook/assets/layout-icicles-settings.png>)

So, if the total lights on the string is 80 and the drop pattern is 3,4,5,4, this indicates that the first drop has 3 nodes, the next 4, then 5 then 4.

This pattern is then repeated until 80 nodes have been accounted for.

Use a 0 in the pattern to leave a gap where a drop would be. 3,0,5, for example, gives a drop of 3, an empty place and a drop of 5.

Alternate Nodes will skip every other hole to allow wiring up and down each icicle and prevent wire splicing.

![Node Layout of icicles with the pattern 3,4,5,4 and Alternate Nodes on: in the first drop, node 3 sits between nodes 1 and 2](<../../../.gitbook/assets/layout-icicles-node-layout.png>)

## Model Settings

| **Options/Setting** | **Description** |
| --- | --- |
| **# Strings** | Number of physical strings, normally one per controller port (1 to 100, default 1). |
| **Nodes/String** | Number of nodes in each string (1 to 2000, default 80). Shown as **Lights/String** when the whole string is one color or one node. |
| **Alternate Nodes** | When enabled, skips every other hole so the string can be wired down and back up each icicle drop, avoiding wire splicing. |
| **Drop Pattern** | A comma separated list describing how many nodes are on each successive drop (default `3,4,5,4`). The pattern repeats until all of the lights on the string are accounted for. A 0 leaves an empty place. If the pattern is empty or has only zeros, every drop gets 5 nodes. |
| **Starting Location** | Which end the wiring starts from: **Green Square** (left) or **Blue Square** (right). |

The rows below **Starting Location** are the same for every model. See [Model Settings](model-attribute/README.md).

### Export / Import

An Icicles model can be saved to and loaded from an xModel file. This makes it easy to reuse the same icicle configuration across shows or share it with others.

{% tabs %}
{% tab title="Windows" %}

* **Export:** right-click the model on the Layout tab and choose **Export xLights Model**.
* **Import:** click the **Import Custom** button above the preview, drag a box in the preview, then choose the .xmodel file.

{% endtab %}

{% tab title="Mac" %}

* **Export:** right-click (or Control-click) the model on the Layout tab and choose **Export xLights Model**.
* **Import:** click the **Import Custom** button above the preview, drag a box in the preview, then choose the .xmodel file.

{% endtab %}

{% tab title="iPad" %}

* **Export:** in **Tools > Edit Layout...**, touch and hold the model in the model list and choose **Export as .xmodel...**.
* **Import:** tap the import button (an arrow pointing into a box), the first one below the **+** button, choose the .xmodel file, then tap where the model goes.

{% endtab %}

{% tab title="Linux" %}

* **Export:** right-click the model on the Layout tab and choose **Export xLights Model**.
* **Import:** click the **Import Custom** button above the preview, drag a box in the preview, then choose the .xmodel file.

{% endtab %}
{% endtabs %}
