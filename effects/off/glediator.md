# Glediator

![Icon](<../../.gitbook/assets/image (640).png>)

![Sequencer Grid](<../../.gitbook/assets/image (223).png>)

![Glediator settings with the Select button and Duration Treatment](<../../.gitbook/assets/effect-glediator-settings.png>)

The Glediator effect plays an animation that has been created with the Glediator software. Glediator is a 3rd party application that can generate an unlimited number of effects. Once an effect has been created, it must be saved as a .GLED file.

You may also use Jinx! to create effects. It creates a '.out' file, which can be used as it is; there is no need to rename it.

Place the Glediator effect on the timing cells of the model where you wish to have it. Then select the file:

{% tabs %}
{% tab title="Windows" %}
1. Click **Select...** in the Effect Settings window.
2. Pick a file that is already in the sequence, or click **Add from Disk...** to find a new one. If that file is outside your show and media folders, xLights asks where to copy it.
3. Click **OK**.

The button with the delete icon beside **Select...** removes the file from the effect.

You can also drag a file from File Explorer onto a model in the sequencer grid. xLights then adds a Glediator effect with that file.
{% endtab %}

{% tab title="Mac" %}
1. Click **Select...** in the Effect Settings window.
2. Pick a file that is already in the sequence, or click **Add from Disk...** to find a new one. If that file is outside your show and media folders, xLights asks where to copy it.
3. Click **OK**.

The button with the minus sign beside **Select...** removes the file from the effect.

You can also drag a file from Finder onto a model in the sequencer grid. xLights then adds a Glediator effect with that file.
{% endtab %}

{% tab title="iPad" %}
1. Tap **Select…** in the settings of the effect.
2. Pick a file that is already in the sequence, or tap **Browse Files…** to find a new one.
3. If the file is outside your show and media folders, xLights asks where to copy it.

The **x** beside **Select…** removes the file from the effect.
{% endtab %}

{% tab title="Linux" %}
Same as Windows. Drag files from your file manager.
{% endtab %}
{% endtabs %}

{% hint style="success" %}
**You must configure Glediator to the X,Y dimensions of your model you wish to add effects to.**

The file does not contain its size. xLights reads it with the width and height of the model, so a file made for another size gives a scrambled picture.
{% endhint %}

{% hint style="info" %}
Keep the file in your show folder or one of your media folders. Check Sequence warns you when it is somewhere else, and reports an error when it cannot be found.
{% endhint %}

![Glediator program](<../../.gitbook/assets/pasted image 0 (35).png>)

| **Options/Setting** | **Description** |
| --- | --- |
| **Glediator File** | The Glediator (.gled), Jinx! (.out) or CSV (.csv) file to play on the model. A CSV file has one line per frame, with one brightness value (0 to 255) per pixel, separated by commas. It is drawn in shades of gray. |
| **Duration Treatment** | What to do when the file and the effect are not the same length. **Normal** (default) plays the file once and stops at the end, **Loop** starts again from the beginning, and **Slow/Accelerate** stretches or compresses the file to fit the effect. |
