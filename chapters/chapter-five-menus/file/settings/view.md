# View

## View

![The View page of Preferences](<../../../../.gitbook/assets/prefs-view.png>)

{% hint style="info" %}
**iPad:** The iPad does not have this page. **Hide Preset Previews** is in **Settings > General**, **View > Zoom To Play Marker** sets how the timeline zooms, and the **Handles** button in the Layout Editor sets the handle size. The 3D view uses touch gestures. The base show folder is always available in **Settings**.
{% endhint %}

## Sequencer

### Effect Icon Size

This function enables you to change the size of the tool icons that are used to represent the effects on the effects ribbon. It also sets the size of the buttons on the Layout tab that add models.

Four options are available: Small (the default), Medium, Large and Extra Large.

![The Effect Icon Size list](<../../../../.gitbook/assets/prefs-view-effect-icon-size.png>)

### Color Palette Size

Sets the size of the color buttons on the Color panel: **Normal** (the default) or **Large**.

### Effect Assist Window

![The Effect Assist Window list](<../../../../.gitbook/assets/prefs-view-effect-assist.png>)

"Always On" will display the window in all cases, "Always Off" won’t display the window and "Auto Toggle" (the default) will display the window if the effect supports it, else won't display the window if the effect does not have this capability. Click on an effect in the sequencer grid and expand the Effect Assist window. If "Always On" is selected and the effect is not supported by this window, then you will see a red X in the window.

![The Effect Assist window with a red X, for an effect that does not support it](<../../../../.gitbook/assets/prefs-effect-assist-unsupported.png>)

### Timeline Zooming

Sets the point that stays in place when you zoom the Sequencer timeline: the **Play Marker Position** (the green triangle with the red line, the default) or the **Mouse Marker Position**.

![The timeline with the play marker and the mouse marker](<../../../../.gitbook/assets/prefs-timeline-zoom-markers.png>)

### Hide Preset Previews

Tick this to turn off the animated preview in the Effect Presets window.

![The preview in the Effect Presets window](<../../../../.gitbook/assets/prefs-preset-preview.png>)

### Disable key acceleration when held down

Models on the Layout tab move faster the longer you hold down an arrow key. Tick this to move them at a constant speed.

## House Preview

### Auto Show House Preview

Automatically Show the House Preview Window when the sequence is playing and hide the House Preview when the sequence is stopped.

### Show Play Controls on Preview

This option will display Play, Pause, Stop and a scrub bar on the House Preview to allow control of the sequence playback. They only appear when the House Preview is a floating window (not docked) and is larger than 400 wide by 300 high.

![A floating House Preview with the play controls](<../../../../.gitbook/assets/prefs-house-preview-play-controls.png>)

## Layout

### Model Handle Size

This option will adjust the size of the model handles in the Layout Tab.

![The Model Handle Size list](<../../../../.gitbook/assets/prefs-view-model-handle-size.png>)

There are four sizes available: Normal, Large (the default), Extra Large and Small.

![Normal](<../../../../.gitbook/assets/image (1025).png>)

![Large](<../../../../.gitbook/assets/image (692).png>)

![Extra Large](<../../../../.gitbook/assets/image (973).png>)

### Group Center Crosshair Size

Size of the red crosshair displayed for the group center in the Layout Tab: Large, Normal (the default), Small, Tiny or None.

![The red crosshair at the center of a group](<../../../../.gitbook/assets/image (1).png>)

### 3D Navigation Style

Sets which mouse buttons turn and move the view in the 3D layout and the House Preview. Choose the program you are used to.

| Style | Turn (orbit) | Move (pan) | Zoom |
| --- | --- | --- | --- |
| **xLights** (the default) | Left drag | Middle drag | Mouse wheel |
| **CAD (FreeCAD style)** | Middle + left (or right) drag, or Shift + right drag | Middle drag, or Ctrl + right drag | Mouse wheel, or Ctrl + Shift + right drag |
| **Blender** | Middle drag | Shift + middle drag | Mouse wheel, or Ctrl + middle drag |
| **SketchUp** | Middle drag | Shift + middle drag | Mouse wheel |
| **Fusion 360** | Shift + middle drag | Middle drag | Mouse wheel, or Ctrl + Shift + middle drag |

In every style except xLights, a left click only selects.

{% hint style="info" %}
**Mac:** Use **Cmd** where the table says Ctrl. All the styles except xLights need a mouse with a middle button for some of the moves.
{% endhint %}

### Zoom To Cursor

Zoom to the mouse cursor in the layout tab, or to the center of the screen if disabled. It is on by default.

### Enable Base Show Folder Settings

Adds the **Base Show Folder** section to the Show Folder window. To open that window, click the folder button at the bottom of the Layout tab. A base show folder allows models and controllers to be used across multiple show folders.

![The Show Folder window with the Base Show Folder section](<../../../../.gitbook/assets/prefs-base-show-folder.png>)

Click **Choose Folder...** in that section to set the base show folder, and **Update Now** to bring in its models and controllers. Tick **Update from the base show folder each time the show folder opens** to do this every time.
