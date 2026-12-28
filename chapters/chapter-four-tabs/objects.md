# Objects

## 2D Background Image

The Background image to the layout section i.e your house/yard can be set or changed via the **Background Image** setting. Click an empty part of the preview so that no model is selected. The settings appear below the lists, under **Background Properties**.

Click where indicated and browse to and select the background image. Change the file type if required.

![The background settings with the Background Image row and its browse button](<../../.gitbook/assets/layout-background-properties.png>)

Adjust the width, height and brightness attributes to your preference. The width and height depends on your screen size and resolution. If unsure, start with a .jpg or .bmp image with a resolution of around 1100 \* 500 and adjust the width and height for the best fit. Click on the **Save** button to save the Layout settings.

| Option | Description |
| --- | --- |
| **Background Image** | The picture behind your models. |
| **Fill** | Stretches the picture to fill the whole preview. |
| **Width**, **Height** | The size of the preview (0 to 16384). Your own previews use the same size, so these rows are not shown there. |
| **Brightness** | How bright the picture is (0 to 100). A darker picture makes the lights easier to see. |
| **Transparency** | How see-through the picture is (0 to 100). |
| **2D Bounding Box** | Draws the edge of the preview in 2D. |
| **2D Grid** | Draws a grid in 2D. |
| **2D Grid Spacing** | The distance between the grid lines (5 to 200). **Snap to Grid** uses it too. |
| **X0 Is Center** | Counts the horizontal position from the center of the preview, so 0 is the middle. |

{% hint style="info" %}
**iPad:** In **Tools > Edit Layout…**, open the **Objects** list and tap **2D Background**. You can choose the **Image** and set its **Brightness**, **Alpha** and **Scale to fit**. In 2D, **Grid** and **Bounds** in the view controls show or hide the grid and the bounding box. Change the preview size, the grid spacing and the center in the desktop app.
{% endhint %}

## 3D Objects

3D objects make the 3D view look like your house and yard. They are not lights and have no channels.

To add one, tick **3D** in the bottom bar and set **Preview** to **Default**. Only then can you click the **Add Object** button, the last of the model buttons. Choose **Image**, **Gridlines**, **Terrain**, **Mesh** or **Ruler**. The objects are listed on the **3D Objects** page. Select one to see its properties, move it like a model, or right-click it in the list and choose **Delete**.

{% hint style="info" %}
**iPad:** In **Tools > Edit Layout…**, choose **3D** and the **Default** preview, then open the **Objects** list and tap **+**. Swipe an object to the left to delete it.
{% endhint %}

### Mesh

In 3D Mode, Meshes/Renders of your house or other object can be added to the Layout. OBJ file type is currently supported. OBJ files normally require a MTL Materials files that also must be put next to the OBJ file. It is recommended to put both files in your show folder and also remove any spaces from the file name.

Click the **Add Object** button and select **Mesh**.

![The Add Object menu open with Mesh highlighted](<../../.gitbook/assets/layout-add-object-mesh.png>)

Click the Ellipsis (three dots) button of the **ObjFile** row to select an OBJ file.

![The properties of a new Mesh object with an empty ObjFile row and its browse button](<../../.gitbook/assets/layout-mesh-properties.png>)

Once selected, the OBJ will be displayed in xLights.

![The ObjFile row with the file name Garage.obj](<../../.gitbook/assets/layout-mesh-objfile.png>)

![A garage mesh selected in the 3D view, standing on a grid](<../../.gitbook/assets/layout-mesh-3d.png>)

| Option | Description |
| --- | --- |
| **ObjFile** | The .obj file. |
| **Brightness** | How bright the mesh is (0 to 100, default 100). |
| **Mesh Only** | Draws only the lines of the mesh, without its surfaces (default off). |

If the files that belong to the OBJ have spaces in their names, xLights offers to correct the OBJ file.

### Grid&#x20;

In 3D Mode, Grids can be added to help align models. The grids can be rotated and moved to the desired location. Click **Add Object** and select **Gridlines**.

![The Add Object menu open with Gridlines highlighted](<../../.gitbook/assets/layout-add-object-gridlines.png>)

![An upright green grid selected in the 3D view, with the models of the show next to it](<../../.gitbook/assets/layout-gridlines-3d.png>)

| Option | Description |
| --- | --- |
| **Line Spacing** | The distance between the lines (1 to 1024, default 50). |
| **Grid Width**, **Grid Height** | The size of the grid (1 to 100000, default 1000). |
| **Grid Color** | The color of the lines (default green). |
| **Axis Lines** | Shows the axis lines of the grid (default off). |
| **Point To Front** | Adds a pointer that shows which side is the front (default off). |

### Pictures

In 3D Mode, Multiple Pictures can be added to the Layout. Images can be placed on the ground and also used as the house backdrop. Click **Add Object** and select **Image**.

![The Add Object menu open with Image highlighted](<../../.gitbook/assets/layout-add-object-image.png>)

Click the Ellipsis (three dots) button of the **Image** row to select an image file.

![The properties of a new Image object with an empty Image row and its browse button](<../../.gitbook/assets/layout-image-object-properties.png>)

The file name will appear after an image is selected.

![The Image row with the file name house.jpg](<../../.gitbook/assets/layout-image-object-file.png>)

![A picture of a house standing upright in the 3D view behind the models](<../../.gitbook/assets/layout-image-object-3d.png>)

| Option | Description |
| --- | --- |
| **Image** | A png, bmp, jpg or gif file. A webp file can be chosen, but it doesn't show. |
| **Transparency** | How see-through the picture is (0 to 100, default 0). |
| **Brightness** | How bright the picture is (0 to 100, default 100). |

### Terrain

Terrain is a piece of ground with hills and slopes. Use it when your yard is not flat, so your models stand at the right height. Click **Add Object** and select **Terrain**.

To shape it, tick **Edit Terrain**. Points appear on the grid. Click a point, then drag its arrow up or down.

| Option | Description |
| --- | --- |
| **Image** | A picture to lay over the ground, for example grass or a photo from above. |
| **Transparency** | How see-through the picture is (0 to 100, default 0). |
| **Brightness** | How bright the picture is (0 to 100, default 100). |
| **Line Spacing** | The distance between the points of the grid (1 to 1024, default 50). |
| **Terrain Width**, **Terrain depth** | The size of the ground (1 to 100000, default 1000). |
| **Grid Color** | The color of the grid lines. |
| **Hide Grid** | Hides the lines (default off). |
| **Hide Image** | Hides the picture (default off). |
| **Brush Size** | How large an area moves (1 to 100, default 1). With 1, only the point you drag moves. With a larger number, the points around it get the same height. |
| **Edit Terrain** | Shows the points so you can move them (default off). |

{% hint style="info" %}
**iPad:** Turn on **Edit Heightmap**, choose **Raise** or **Lower**, set **Step** and **Brush**, then tap the ground.
{% endhint %}

### Ruler

A ruler tells xLights how large your layout is in real life. A layout can have one ruler, so **Ruler** is not in the menu once you have it.

1. Click **Add Object** and select **Ruler**.
2. Lay the ruler along something you have measured, such as the garage door.
3. Choose the **Units** (**Meters**, **Centimeters**, **Millimeters**, **Yards**, **Feet** or **Inches**) and type the measured length in **Real Length**.

After that, the properties of each model have a **Dimensions** part with its real size. Models you import that have a real size are scaled to match.

{% hint style="info" %}
**iPad:** The measured length is called **Length**.
{% endhint %}
