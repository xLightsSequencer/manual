# Other

## Other

![The Other page of Preferences](<../../../../.gitbook/assets/prefs-other.png>)

{% hint style="info" %}
**iPad:** **Settings > General** has **Purge Download Cache at Startup**, **Model Rename Alias** and the contact email. **Settings > Collaboration** has **Live collaboration (beta)**. Some choices are where you use them: **Include audio** and **Include videos** in Package Sequence, the quality in Export House Preview, **Zones** (the zone indicator) in the Layout Editor, and **Show tips on startup** in **Help > Tip of the Day**. The other settings on this page are not on the iPad.
{% endhint %}

## General

### Email Address

This setting allows the user to provide a contact email for when xLights submits a crash report. This is completely optional.

### Use Key Bindings From

Sets where your keyboard shortcuts are kept. **Show Folder** (the default) keeps a separate set for each show folder. **AppData-shared** uses one set for all your show folders. The first time you switch, xLights copies the shortcuts you have now.

### Use custom color picker

Uses the xLights color window instead of the one of your operating system. It has a color field, sliders, a hex value, common colors and the colors you used recently. The **System Picker...** button still opens the window of the operating system. It is off by default.

### Purge download cache at startup

Clear out the vendor model download cache on startup. This will download the vendor model list again on every startup, which makes sure the model list is always up to date. It is recommended to enable this option on fast internet connections. It is off by default.

### Live collaboration (beta)

Adds **File > Collaborate**, which lets several people edit one sequence at the same time. It is off by default.

## Rendering

### GPU Rendering

Uses the graphics card to render the effects that support it. It is on by default, and is shown only if xLights finds a graphics card it can use. If effects look wrong, turn it off to see if the graphics card is the cause.

### Shaders on Background Threads

Windows only. Renders shader effects on background threads. This can help improve render times of shaders. It is off by default.

### Prompt issues during batch render

If enabled (the default) this will prompt the user about errors during batch render. These errors could be related to missing models and missing effect files. This will cause batch render to pause and require the user to interact with the process. If disabled, these errors will be ignored and render will be skipped for the models involved.

### Hardware Video Decoding

This setting allows xLights to use the computer's GPU to decode video files. It is on by default. If you are having issues with video files not displaying, it is recommended to disable this setting.

### Video Decoder

{% tabs %}
{% tab title="Windows" %}

Sets the engine used to decode video files. The list is gray when **Hardware Video Decoding** is off.

![The Video Decoder list](<../../../../.gitbook/assets/prefs-other-video-decoder.png>)

| Decoder | Description |
| --- | --- |
| DirectX11 (the default) | Uses the DirectX 11 media library that is part of Windows |
| FFmpeg Auto | The FFmpeg library included in xLights chooses the hardware decoder |
| FFmpeg CUDA | FFmpeg uses the NVIDIA hardware decoder |
| FFmpeg QSV | FFmpeg uses the Intel Quick Sync hardware decoder |
| FFmpeg Vulkan | FFmpeg uses the Vulkan hardware decoder (not recommended) |
| FFmpeg AMF | FFmpeg uses the AMD Radeon hardware decoder |
| FFmpeg DirectX11 | FFmpeg uses DirectX 11 |

{% endtab %}

{% tab title="Mac" %}

There is no list. xLights uses the video decoder of macOS.

{% endtab %}

{% tab title="Linux" %}

There is no list. xLights tries VAAPI first, and then VDPAU.

{% endtab %}
{% endtabs %}

### Preview Graphics (restart required)

Windows and Linux only, in versions of xLights that include Vulkan. Sets how the previews and the sequencer grid are drawn: **Auto** (the default), **OpenGL** or **Vulkan**. Auto uses OpenGL, and changes to Vulkan only if OpenGL would run without the graphics card. Restart xLights after you change this.

## Layout and Controllers

### Double-click on Layout Opens

Sets what a double-click on a model in the layout does. **Faces/States/Submodels** (the default) opens the window to edit the faces, states and submodels of the model. **Unassigned** does nothing.

### Alias When Renaming a Model

When you rename a model, xLights can keep the old name as an alias. Sequences that use the old name can then still find the model. Choose **Always Prompt** (the default), **Always Yes** or **Always No**.

### Link Controller Upload

When set to **Inputs and Outputs** (the default), **Upload Output** uploads both the inputs and the outputs, and the **Upload Input** button is hidden. Set it to **None** to have a button for each.

![The buttons with Link Controller Upload set to None](<../../../../.gitbook/assets/prefs-upload-buttons-not-linked.png>)

![The buttons with Link Controller Upload set to Inputs and Outputs](<../../../../.gitbook/assets/prefs-upload-buttons-linked.png>)

### Controller Ping Interval (seconds, 0 = off)

How often xLights checks whether the controllers in the list on the Controllers page of the Layout tab can be reached. The value can be 0 to 300. The checks run only while that page is open. The default is 0. xLights then checks only the controller you have selected, every 10 seconds.

### Ignore vendor model recommendations

Always shown on Windows. On a Mac and on some Linux builds it is not shown. When this is off, xLights offers the vendor's certified model if you load a model that matches one. On Windows it is on by default. Leave it on.

## Moving Head Position Zones

These settings are for DMX moving heads that have position zones.

### Enable Position Zones

Uses the position zones of your moving heads. It is on by default. Turn it off to ignore all the zones without deleting them.

### Show Zone Indicator in Preview

Shows an orange ring at the fixture in the preview while a zone applies. It is off by default.

## Video Export

### Video Codec

Sets the video codec used when you export the House Preview to a video: **Auto**, **H.264** (the default), **H.265** or **MPEG-4**. H.264 is recommended. MPEG-4 is an older standard that will create large video files.

### Bitrate (KB/s, 0 = auto)

Set the bitrate of the exported video file. 0 (the default) is automatic, and the highest value is 90000.

## Packaging Sequences <a href="#packaged-sequences" id="packaged-sequences"></a>

### Exclude Videos

If selected, video files are left out when a sequence is packaged with the Package Sequence option. This makes the package smaller, but the person who gets it does not have the videos. It is off by default.

### Exclude Audio

If selected, when a sequence is packaged the audio file is skipped as it is generally not legal to share audio files with other people. When the recipient opens the sequence they will need to point to where the audio file is on their computer. It is off by default.

{% hint style="warning" %}
If excluding the audio from a packaged sequence, it is necessary to provide the source of the audio file to those the packaged sequence is being sent to. This is best done by filling in the metadata on the sequence settings for the song, artist, album, and music URL (link for download).
{% endhint %}

## Tip Of The Day

### Minimum Tip Level

Sets the level of the tips of the day you will receive: Beginner (the default), Intermediate, Advanced or Expert. **Off** will disable the tip of the day.

![The Minimum Tip Level list](<../../../../.gitbook/assets/prefs-other-tip-level.png>)

### Recycle tips once all seen

Shows the tips again from the start after you have seen them all. It is off by default.
