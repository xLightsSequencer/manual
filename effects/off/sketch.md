# Sketch

![Settings of the Sketch effect](<../../.gitbook/assets/effect-sketch-settings.png>)

The Sketch effect lets you trace out a path (a "sketch") and have it progressively drawn onto your model over the duration of the effect. You draw the sketch in the **Effect Assist** pane, optionally tracing over a background reference image, and the effect then renders that path being drawn on. Each separate path in the sketch is drawn in the next color from the selected palette.

You can either have the sketch draw in over a set percentage of the effect (with the fully drawn sketch held for the remainder), or enable **Motion** so the path is continuously drawn and erased to create simple "motion graphics" style elements.

The settings of the effect have links to two videos: [Sketch Effect Demo](https://vimeo.com/696352082) and [Sketch Tracing Demo](https://vimeo.com/698053599).

## Draw the sketch

![Effect Assist pane with a sketch traced over a background image](<../../.gitbook/assets/effect-sketch-assist.png>)

The actual path is created and edited in the **Effect Assist** pane rather than on the settings of the effect. If you don't see the pane, open it from the [View > Windows](../../chapters/chapter-five-menus/view/windows.md) menu.

1. Select the Sketch effect in the grid.
2. To trace a picture, choose it as **Background** in the settings of the effect. It then shows behind the canvas in the Effect Assist pane.
3. In the Effect Assist pane, click **Start**. Then click in the canvas for each point of the path. Press **Shift** to change between a straight line and a curve.
4. Click **End** to finish the path, or **Close** to join its end to its start.
5. Drag the points to correct the path. On a curve, drag its handles too.
6. Click **Start** again for the next path. It gets the next color.

| Button or key | What it does |
| --- | --- |
| **Start** | Starts a new path. |
| **Continue** | Goes on drawing at the end of the selected path. Not for closed paths. |
| **End** | Ends the path. The **Esc** key does the same. |
| **Close** | Joins the end of the path to its start. The **Space** key does the same. |
| **Shift** key | Changes the next segment: a straight line, a curve with one handle, or a curve with two handles. |
| **Delete** key | Removes the selected point. |
| Mouse wheel | Zooms the canvas. Hold the middle mouse button to move it. |
| **Import Sketch**, **Export Sketch** | Opens or saves a sketch as a file (.xsketch), to use it in another effect. |
| **Import SVG** | Makes a sketch from an SVG drawing. |
| **Clear Sketch** | Removes all paths. |

The **Paths** list shows the paths in the order in which they are drawn. Use the up and down buttons to change the order, and **Path Description** to give a path a name. Right-click a path to reverse its direction, delete it, move it, or sort all paths by their description.

{% hint style="info" %}
**iPad:** There is no Effect Assist pane. Draw in the **Sketch Path** editor in the settings of the effect. It has modes to drag points, add a line and add a curve, and buttons to start a new path, import an SVG, close or open a path, change the order, undo and delete.
{% endhint %}

## Settings

| **Options/Setting** | **Description** |
| --- | --- |
| **Sketch** | Read-only display of the active sketch. The sketch itself is drawn and edited in the Effect Assist pane. |
| **Background** | An image used as a tracing reference inside the Effect Assist pane. The image is not rendered into the effect output — it is only there to help you trace the sketch. |
| **Opacity** | Opacity of the background image in the Effect Assist pane (0 to 255, default 48). Has no effect on rendering; it only controls how prominent the reference image is while you sketch. |
| **Draw Percentage** | Percentage of the effect duration over which the sketch progressively draws on (0 to 100, default 40). The remaining duration shows the fully drawn sketch. Disabled when Motion is enabled. Has a value curve. |
| **Thickness** | Line thickness, in pixels, used when drawing the sketch (1 to 25, default 1). Has a value curve. |
| **Motion** | When enabled, the sketch is drawn over the entire effect duration but only a percentage of it is rendered at any given moment, creating simple motion-graphics-like effects. Off by default. Enabling Motion disables Draw Percentage. |
| **Motion Percentage** | When Motion is enabled, the percentage of the sketch to render at any given time (1 to 100, default 100). Has a value curve. |
