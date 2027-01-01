# Video

![Icon](<../../.gitbook/assets/image (289).png>)

![Sequencer Grid](<../../.gitbook/assets/image (738).png>)

![Video effect settings](<../../.gitbook/assets/effect-video-settings.png>)

The Video effect plays a video file on a model. Supported file types are \*.avi, \*.mp4, \*.mkv, \*.mov, \*.asf, \*.flv, \*.mpg, \*.mpeg, \*.wmv and \*.m4v files.

{% tabs %}
{% tab title="Windows" %}

xLights reads videos with FFmpeg, so you can use all the file types above.

{% endtab %}

{% tab title="Mac" %}

xLights first tries to read the file with macOS itself. If macOS cannot read it, xLights uses FFmpeg.

{% endtab %}

{% tab title="iPad" %}

The iPad can only play videos that iPadOS itself can play. For other files you see **Video May Not Play on iPad**. Convert the file on a computer to an .mp4 or .mov file with H.264 or HEVC video, for example with HandBrake, and choose the new file. If you choose a file that is not in your show folder or a media folder, xLights asks which of them to copy it to.

{% endtab %}

{% tab title="Linux" %}

xLights reads videos with FFmpeg, so you can use all the file types above.

{% endtab %}
{% endtabs %}

| Option/Settings | Description |
| --- | --- |
| **Sync to audio file** | Uses the audio file of the sequence as the video and keeps the two in step. For sequences whose media is a video file. The settings for the file, start time, duration and speed are then not available. |
| **Select...** | Chooses the video file. The preview and the name of the file are shown next to it. |
| **Start Time** | The point in the video, in seconds, where the effect starts. The default is the beginning. |
| **Duration** | The length of the video. You cannot change it. |
| **Match Effect To Video Duration** | Makes the effect as long as the video. |
| **Duration Treatment** | <p>What to do when the video and the effect do not have the same length.</p><p><strong>Normal</strong> (the default) plays the video once. If the video is shorter than the effect, the rest of the effect is blue.</p><p><strong>Normal No Blue</strong> plays the video once. If the video is shorter than the effect, the rest of the effect is blank.</p><p><strong>Loop</strong> starts the video again from its beginning when it ends before the effect.</p><p><strong>Slow/Accelerate</strong> changes the speed of the video so that it fits the effect.</p><p><strong>Manual</strong> plays the video once at the speed that you set with <strong>Speed</strong>.</p><p><strong>Manual and Loop</strong> does the same and starts the video again when it ends.</p> |
| **Speed** | The speed of the video (-10.00 to 10.00, default 1.00). 2.00 is twice as fast and a negative number plays it backward. Only available with **Manual** and **Manual and Loop**. Has a value curve. |
| **Maintain Aspect Ratio** | On: the video keeps its own shape (such as 16:9), with black bars if needed. Off: the video is stretched to fill the model. |
| **Crop Left**, **Crop Right**, **Crop Top**, **Crop Bottom** | Uses only a part of the picture (0 to 100). All four are measured from the left or the bottom edge. The full picture is 0 for left and bottom and 100 for right and top. With **Crop Left** at 25 and **Crop Right** at 75 you see the middle half. All have a value curve. |
| **Transparent Black** | Makes black pixels transparent, so that the layers below show through. The slider sets how bright a pixel can be and still count as black (0 to 300, default 0). |
| **Sample spacing** | At 0 (the default) the video is resized to the model. Above 0 (up to 200), xLights does not resize it, but takes one pixel of the video every so many pixels. This keeps the colors crisp, for example for a video that was made for the pixels of your model. |

{% hint style="danger" %}
Keep your videos in the show folder or in a media folder. If you move or delete a video, the effect cannot find it anymore.
{% endhint %}

{% hint style="warning" %}
If the model is solid red, xLights cannot find or read the video file. You also see red on a model that is only one pixel high in the chosen render style, such as a single string.

**Tools > Check Sequence** lists the Video effects with a missing or unreadable file. It also warns when a video is outside the show folder, is more than 10 times larger than the model, or is shorter than the effect with **Normal** as **Duration Treatment**. Very large videos make rendering slower, so make them smaller first.
{% endhint %}
