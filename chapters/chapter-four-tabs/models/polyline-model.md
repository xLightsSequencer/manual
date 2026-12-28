# PolyLine Model

### **PolyLine Model**

![Poly Line model with four segments, a green square at the first point and blue squares at the others](../../../.gitbook/assets/base649c15adbfe91d234f.png)

The Poly Line model enables several straight line or curved segments to be drawn as one model (rather than having to draw them as individual models).

This model is useful for the roof line, rafters, fences, etc where the lines are at an angle to each other.

<figure><img src="../../../.gitbook/assets/layout-polyline-settings.png" alt="Property list of a Poly Line model with 50 nodes and one string"><figcaption></figcaption></figure>

#### Drawing a Poly Line

Other models are drawn by dragging. A Poly Line is drawn one point at a time:

1. On the Layout tab, click the **Poly Line** button above the preview.
2. Click in the preview where the line starts.
3. Click each corner, in the order the lights are wired.
4. At the last point, double-click, or click once and press **Enter** (**Return** on a Mac) or **Esc**.

{% hint style="info" %}
**iPad:** in **Tools > Edit Layout...**, tap the **+** button and choose **Poly Line**. Tap where the line starts, then tap each corner. Tap **Done** in the bar at the top to finish. With a keyboard you can also press **Return** or **Esc**. See [Layout Editor on the iPad](../../chapter-seven-ipad/layout-editor.md).
{% endhint %}

Select the model to see its points. The first point is a green square, the others are blue. Drag a point to move it. In the 2D view there are also four blue squares at the corners around the model. Drag one of those to resize the whole model.

#### Nodes and Strings

The **# Nodes** defines the total number of nodes for the entire model, the **Lights/Node** is normally one and the **Starting Location** can be the Green Square (the first point you drew) or the Blue Square (the last point).

**Strings** is the number of physical connections i.e. ports to the controller. With more than one string, a **Start Nodes** group appears, where you enter the node each string starts at.

#### Drop Pattern

The drop pattern allows the Poly Line to be used as icicles. It lists how many nodes hang on each drop, separated by commas, and repeats along the line. `3,5,4` makes a drop of 3, then 5, then 4, then 3 again. A negative number makes that drop point up instead of down. `1` is a plain line.

**Alternate Drop Nodes** will skip every other hole to allow wiring down and back up each icicle and prevent wire splicing.

#### Segments

The **Segments** group has one row for each segment of the line.

![Poly Line property list with the Segments group expanded](../../../.gitbook/assets/layout-polyline-segments.png)

At first xLights spreads the nodes evenly over the whole length of the line. As soon as you type a number for a segment, every segment keeps the number in its own row, and **# Nodes** becomes the total. To go back to even spacing, type a new value in **# Nodes**.

If you use a drop pattern, the segment numbers count drops, not nodes.

You may end up with some in-between lines you don't want, for example where the wire jumps from one roof edge to the next. Click each row in the **Segments** group. The segment you click turns magenta in the preview. Once you get to one of the "in-between" lines you don't want, type a **0** for its size and its lights disappear from the drawing.

Each segment is a strand, so you can name your segments in **Strand/Node Names**.

{% hint style="info" %}
**iPad:** **# Nodes** is read-only; change the **Segment** rows instead. A segment has at least 1 node, so an in-between line can't be hidden on the iPad. Set it to 0 on a desktop computer.
{% endhint %}

#### Corner Settings

The **Corner Settings** group has one row for each point. It decides which segment has a light right at the corner:

* **Leading Segment**: the segment before the corner has its last light on the corner.
* **Trailing Segment**: the segment after the corner has its first light on the corner.
* **Neither** (default): both segments stop half a space away from the corner.

The corner settings are used once the segments have their own node counts. They do nothing while the nodes are spread evenly.

#### Reversing the Wiring

To reverse the wiring direction of the whole model, right-click the Poly Line on the Layout tab and choose **Swap Start/End**. This flips the start and end points so the model runs the other way without having to redraw it. The model must be unlocked.

{% hint style="info" %}
**iPad:** select the model and tap the button with the two arrows in the bar of the selected model.
{% endhint %}

#### Adding Segments

To add a segment to an existing model, select the model and click the segment you want to split. The segment turns magenta. Then right-click it.

![Right-click menu of a selected Poly Line segment, with Enter Segment Size, Add Point and Define Curve at the top](../../../.gitbook/assets/layout-polyline-segment-menu.png)

Select **Add Point** and a point will be added to the segment. The number of segments will increase by one. You can then work with the new segment and change the number of nodes in the **Segments** group.

The commands at the top of the menu are:

| **Command** | **Description** |
| --- | --- |
| **Enter Segment Size** | Asks for the number of nodes on this segment. It works only after a number has been typed in the **Segments** group; while the nodes are spread evenly, type the number there instead. |
| **Add Point** | Splits the segment in two. Not shown for a curved segment. |
| **Define Curve** | Turns the segment into a curve. See below. |
| **Remove Curve** | Makes a curved segment straight again. |
| **Delete Point** | Removes a point. It works in the 3D view only: tick **3D**, click the point, then right-click it. A Poly Line keeps at least two points. |

These commands are missing when the model is locked or comes from the base show folder.

{% hint style="info" %}
**iPad:** touch and hold a segment for **Add Point**, **Define Curve** or **Remove Curve**, or a point for **Delete Point**. There is no **Enter Segment Size**; use the **Segment** rows in the model's properties.
{% endhint %}

#### Segment Curves

Click a segment so that it turns magenta, then right-click it.

You can then modify the straight line segment into a curved segment by selecting **Define Curve**. Two red squares appear, one on each end of the segment. Grab one end of the segment and drag it in the direction that you want the line to curve. Then select the other end of the segment and drag it in the direction you want to form a curve. The red squares stay behind and bend the line.

![Segment right after Define Curve, with a red square on each end](../../../.gitbook/assets/layout-polyline-curve-1-defined.png)![One end of the segment, circled](../../../.gitbook/assets/layout-polyline-curve-2-first-end.png)![The segment bends after the first end was dragged](../../../.gitbook/assets/layout-polyline-curve-3-first-dragged.png)![The other end of the segment, circled](../../../.gitbook/assets/layout-polyline-curve-4-second-end.png)![Curved segment after both ends were dragged, with a red line from each end to its red square](../../../.gitbook/assets/layout-polyline-curve-5-finished.png)

Click the segment's row in the **Segments** group. The curve turns magenta and two straight red lines will be displayed, one from either end. Clicking the curve itself in the preview works only when it is drawn very large, so zoom in first if you want to do that. You can then grab the red square at the end of a line and drag it in any direction to stretch or move the curve.

![The red squares at the ends of the control lines, circled](../../../.gitbook/assets/layout-polyline-curve-7-controls.png)![Larger curve after both red squares were dragged outward](../../../.gitbook/assets/layout-polyline-curve-8-stretched.png)

## Model Settings

| **Options/Setting** | **Description** |
| --- | --- |
| **# Nodes** | Total number of nodes on the whole line (1 to 10000, default 50). For dumb strings (the whole string is one color) this is labelled **# Lights**. Typing a value here spreads the nodes evenly over all segments. |
| **Lights/Node** | Number of lights in each node (1 to 300, default 1). Not shown for dumb strings (the whole string is one color). |
| **Strings** | Number of connections from the prop to your controller (1 to 48, default 1). |
| **Start Nodes** | Shown with more than one string: the node at which each string starts. |
| **Starting Location** | The end where the wiring starts: **Green Square** (default) or **Blue Square**. |
| **Drop Pattern** | Nodes on each drop, separated by commas (default 1). Negative numbers point up. |
| **Alternate Drop Nodes** | Every other node is used on the way down and the rest on the way back up. |
| **Height** | Stretches or shrinks the length of the drops in the preview (default 1). A negative value turns them over. Can't be changed while the model is locked. |
| **Segments** | Number of nodes, or drops, on each segment. |
| **Corner Settings** | Which segment has a light on each corner: **Leading Segment**, **Trailing Segment** or **Neither** (default). |

The rows below these are the same for all models. See [Model Settings](model-attribute/README.md).

## MultiPoint Model

A MultiPoint model also has points that you place one by one, but every point is one node. Use it when each light has its own spot, for example on a curved prop. It has no curves, segments or drops.

{% hint style="info" %}
A MultiPoint model can only be made on the iPad. Windows, Mac and Linux have no button for it, but a show that has one opens and can be edited there.
{% endhint %}

On the iPad, tap the **+** button in the layout editor, choose **MultiPoint**, tap each light in wiring order and then tap **Done**. **Map from lights** can also save its result as a MultiPoint model. See [Layout Editor on the iPad](../../chapter-seven-ipad/layout-editor.md).

| **Options/Setting** | **Description** |
| --- | --- |
| **# Nodes** | Number of points. This is read-only: add or delete points in the layout to change it. For dumb strings (the whole string is one color) this is labelled **# Lights**. |
| **Strings** | Number of connections from the prop to your controller (1 to 48, default 1). |
| **Indiv Start Nodes** | Shown with more than one string. Tick it to enter the node at which each string starts. |
| **Height** | Not needed for this model. Changing it doesn't change the drawing. |
