# Glossary

## Alias

An **alias** is another name for a model, group or submodel. xLights uses it to find the right model when an imported sequence calls it something else.

## Base Show Folder

A **base show folder** is a second folder with controllers and models that several shows can share. See [Base Show Folder](../chapters/chapter-four-set-up/directories.md#base-show-folder).

## Bulk Edit

**Bulk editing** is a way to change the settings on multiple effects at the same time, rather than having to do each individually. Select multiple effects by highlighting them, and right-click the setting you would like to change. Then select **Bulk Edit**.

## Buffer

**Buffer** or Render Buffer is the 2D grid representation of a model or model group used to render the effects on. Each Model has a "Default" Render Buffer that can be viewed using the Node Layout Dialog. The buffer settings are on the **Buffer** tab of the Layer Settings window. Open it with **View > Windows > Layer Settings**. On the iPad they are under **Buffer** in the inspector.

## Channel

A **channel** is the smallest controllable element that xLights can control. The channel value may be set to on or off, or in many cases, a value that is between these two. Each channel has a level which is 256 "steps" divided over a range of 0 (off) to 255 (fully on). Below are some common examples of light types and channels.

* AC Lights (both incandescent and LED) will use one channel per outlet on the controller.  The entire string of lights reacts the same way when a command is sent to it, therefore all the lights are considered to be a single channel.
* Dumb RGB lights will use one channel per color (Red, Green, and Blue) for each string of lights, or a total of three channels. The entire string of lights will react the same, and you can't control individual LEDs.
* Smart RGB lights will use one channel per color (Red, Green, and Blue) per node. Therefore, the total number of channels will be 3 times the number of nodes/pixels. Note that some strings of smart pixels will have multiple LEDs that will all react the same.  The number of channels is 3 times the number of chips that control the LEDs, not the number of LEDs itself.

## Color Curve

A **color curve** is a color that changes while the effect plays, or from one side of the model to the other. You can use it in place of a plain color in the Colors window.

## Command Palette

The **Command Palette** is a search box for menu commands and effects. See [Command Palette](../chapters/chapter-four-sequencer/command-palette.md).

## Controller

A **controller** is the hardware that your lights are connected to. In xLights you add your controllers on the **Controllers** page of the **Layout** tab. A controller can be active, active in xLights only, or inactive.

## DDP

**DDP** (Distributed Display Protocol) is a high efficiency data protocol. It is more efficient than Art-Net or E1.31. This protocol is supported by most modern controllers (2021+). It is NOT supported by all Ethernet based controllers. FPP/Kulp, Falcon FW 2.58+, HinksPix, ESPixelStick, WLED FW 0.12+, Genius, and Minleon all support it.

## DMX

**DMX** or **DMX512** is a standard protocol for digital communication that is commonly used to control stage lighting and theatrical effects. (ex: moving lights, color changing lights, fog machines, etc.). It has also been adapted to be used with many Christmas light controllers.

* DMX uses an RS-485 serial hardware interface.
* Each DMX signal/output is a set of 512 separate channels.
* Each DMX output of 512 channels is defined as a Universe.
* Each DMX device is addressed to a specific DMX channel or range of channels.
* DMX devices can be daisy-chained together.  The last device may need to be terminated for the chain to function properly.

## E1.31

**ANSI** **E1.31** also known as Streaming ACN or sACN is a standard to transport DMX512 data over IP networks. The protocol is supported by xLights and most Ethernet based hardware controllers available today.

## Effect

An **Effect** is what xLights uses to determine which lights are on at which intensity and color on a model, submodel, or group.  See below for the Built-in Effects in xLights. Note that through the use of layers, buffering render styles, and other options, additional effects can be generated from these.

{% content-ref url="../effects/off/" %}
[off](../effects/off/)
{% endcontent-ref %}

## Effect Symbol

An **effect symbol** is a set of effect settings with a name. All effects that are linked to it change together. See [Effect Symbols](../chapters/chapter-four-sequencer/effect-symbols.md).

## Face (aka Singing Face)

A **face** is a setting of a model that tells xLights which lights are the mouth shapes and the eyes. With it, the model can look as if it is singing the song. This requires a lyric track to function well.

{% content-ref url="../chapters/chapter-four-sequencer/singing-faces/" %}
[singing-faces](../chapters/chapter-four-sequencer/singing-faces/)
{% endcontent-ref %}

## FPP (Falcon Player)

The **Falcon Player** (FPP) is a lightweight, optimized, feature-rich sequence player designed to run on low-cost SBCs (Single Board Computers). It was originally created to run on the Raspberry Pi, hence the middle 'P' in the short name. The FPP software runs on more than just the Raspberry Pi, such as the BeagleBone Controllers, but the name has remained.

FPP is a software solution that you download and install on hardware which can be purchased from numerous sources around the internet. FPP aims to be controller agnostic, it can talk E1.31, DMX, Pixelnet, and Renard to hardware from multiple hardware vendors.

## FSEQ

This is the file format that xLights sequences are stored in for playback on various platforms, most commonly xSchedule and FPP.  FSEQ files have multiple versions and compression types. V1 FSEQ files have no compression. V2 FSEQ files can be uncompressed  or use the ZStandard or zLib compression format. Not all software and/or hardware support all the versions and compression types.

{% hint style="warning" %}
The FSEQ file will become very large with high channel counts, long sequence lengths, or when certain effects such as video are added.  This can be of concern with small storage drives or slow connection speeds.
{% endhint %}

{% hint style="danger" %}
xLights will not open FSEQ files to allow for editing of the sequence.  The XSQ files are used for that purpose.  An FSEQ file can always be generated from the XSQ files if the FSEQ files were deleted, but the XSQ files **cannot** be generated from the FSEQ files.
{% endhint %}

## Group (aka Model Group)

A **Group** is simply a combination of models and/or submodels. Effects can be placed on groups so that they will be displayed on multiple props or even the entire display. Note that the order of the models/submodels impacts how effects are displayed for certain render styles.

{% content-ref url="../chapters/chapter-four-tabs/model-groups.md" %}
[model-groups.md](../chapters/chapter-four-tabs/model-groups.md)
{% endcontent-ref %}

## IP

**IP** or IP address is the numerical label assigned to each device connected to a computer network.

## Jukebox

The **jukebox** is a window with 50 buttons. Each button can play an effect live. See [Jukebox](../chapters/chapter-five-menus/view/windows.md#jukebox).

## LOR (Light-O-Rama)

**Light-O-Rama** is a company/lighting system designed for animated lighting displays. All in one system with proprietary software and hardware. Some of the LOR protocols/standards have been reverse engineered and ported to xLights. Currently supported LOR devices and formats:

* Importing of S2, S4, S5, S6 SuperStar and Pixel Editor Sequences
* Controlling LOR controllers in DMX mode.
  * Must be configured with the LOR Hardware Utility
* Controlling LOR controllers in LOR protocol mode with a LOR dongle. Choose the protocol **LOR** or **LOR Optimised**.
  * Not recommended if DMX mode is available.
* Converting LOR Singing Faces Channel Data to Phonemes data.

## Matrix

A **matrix** is simply a combination of rows and columns. Most commonly, a matrix is a model that is made up of panels (P5 and P10 being the most common) or pixels laid out in a grid fashion.

## Model

A **model** in xLights defines all the required characteristics of a single physical element (prop) in your display.

{% content-ref url="../chapters/chapter-four-tabs/models/" %}
[models](../chapters/chapter-four-tabs/models/)
{% endcontent-ref %}

## Moving Head

A **moving head** is a DMX light that can turn, tilt and change its beam. xLights has models for it and the Moving Head effect.

{% content-ref url="../effects/off/moving-head.md" %}
[moving-head.md](../effects/off/moving-head.md)
{% endcontent-ref %}

## Multicast

**Multicast** is a one-to-many communication technique over an IP network. A data packet is sent from one device and can be received by multiple endpoints. It can be more efficient as no acknowledgment from the receivers is required, but sends more information over the network.

## Node

A **node** is one controllable element on a string of lights. For RGB lights it is a combination of Red, Green, and Blue channels in any order. This can be, but is not necessarily, the same as the number of LEDs.  Some strings will use multiple LEDs in a single pixel. All LEDs that act together based on the wiring of the lights are considered a single node. An RGB node uses 3 channels, an RGBW node uses 4, and a node with a single color uses 1.

## Null Pixel

A **null pixel** is a pixel that is used to pass data to other pixels, but does not light up itself. The controller setting must be configured to skip these pixels.

## Pixel

**Smart Pixel,** or **Pixel**. Each individual LED is addressable. In xLights, taken to be the same as a Node.

## Port

The physical output number of a connection on a controller.

## Presets (aka Effect Presets)

**Presets** or Effect Presets are a way of saving an effect or effects, including their settings and/or layering, so that it can be easily available for use in the same or other sequences, or shared with others.

{% content-ref url="../chapters/chapter-four-sequencer/effect-presets.md" %}
[effect-presets.md](../chapters/chapter-four-sequencer/effect-presets.md)
{% endcontent-ref %}

## Preview

A **preview** is a view of your display on the screen. The House Preview shows the whole display and the Model Preview shows one model. You can add more previews on the Layout tab, for example for a second house. See [Layout Preview](../chapters/chapter-four-tabs/layout-preview.md).

## Render

**Rendering** is the process which xLights uses to take the effects on the sequencer tab and generate them on the models. Rendering will generally take place automatically when working with a single effect on an existing model. When working with groups, layers, or making large amounts of changes, **Render All** is often needed.

## Sequence

A **sequence** is the file which contains the information about which effect is placed on which model, in order to make the actual lights display. There will be two files for each sequence - the XSQ file, which is used by xLights to generate the data, and the FSEQ file which is used by the show player to control the lights. A sequence can also be packed with its media in one package file, see [XSQZ](#xsqz).

## Show Directory

The **Show Directory** or Show Folder is the folder location on the computer's hard drive where xLights will store all the light show related files and data.

{% content-ref url="../chapters/chapter-four-set-up/directories.md" %}
[directories.md](../chapters/chapter-four-set-up/directories.md)
{% endcontent-ref %}

## State

A **state** is a setting of a model that gives names to groups of its lights, for example the digits of a sign. The State effect turns them on by name.

{% content-ref url="../effects/off/state.md" %}
[state.md](../effects/off/state.md)
{% endcontent-ref %}

## Strand

A **strand** is the number of times a string of lights folds or zig-zags back and forth. For example, a string of lights that starts at the bottom of a model, goes up, down, up and finally back down would have 4 strands.   The total number of pixels per string is divided equally to each of the strands.

## String

A **string** in xLights is the number of physical connections to a controller. It is **NOT** the number of physical strings that are connected together.  For example, in xLights there is no difference between 1 physical string of 250 pixels and 5 physical strings of 50 pixels each connected or spliced together - both of these would be seen as 1 string of 250 pixels in xLights.

## Sub-Buffer

A **sub-buffer** is a part of the render buffer. An effect can be limited to it, so that it only covers that part of the model. It is set on the **Buffer** tab of the Layer Settings window.

## Submodel

A **Submodel** is a selection of the full model. This allows you to split models into smaller parts for sequencing.

{% content-ref url="../chapters/chapter-four-tabs/sub-models.md" %}
[sub-models.md](../chapters/chapter-four-tabs/sub-models.md)
{% endcontent-ref %}

## Timing Track

A **timing track** is a row of marks at the top of the sequencer grid, for example one mark for each beat. Effects can snap to the marks. Lyrics are kept in timing tracks too.

{% content-ref url="../chapters/chapter-four-sequencer/timing-tracks.md" %}
[timing-tracks.md](../chapters/chapter-four-sequencer/timing-tracks.md)
{% endcontent-ref %}

## Unicast

**Unicast** is a one-to-one transmission from one point in the IP network to another point. The sender and receiver are each identified by an IP address.

## Universe

A **Universe** is a grouping of channels normally totaling 510 or 512 channels. In DMX a universe is one physical output on the light console. With E1.31 it is used to group channels into blocks for sending over Ethernet.

## Value Curve

A **Value Curve** allows an effect setting to change over the duration of the effect. For example, if the user wants to increase the line thickness of an effect, a "Ramp" value curve would be used on the line thickness setting. Value Curves can also be manually defined by the user.

{% content-ref url="../chapters/chapter-four-sequencer/value-curves.md" %}
[value-curves.md](../chapters/chapter-four-sequencer/value-curves.md)
{% endcontent-ref %}

## View

A **view** is a list of the models and groups you want to see in the sequencer, in the order you choose. The **Master View** has everything that is in the sequence.

{% content-ref url="../chapters/chapter-four-sequencer/views.md" %}
[views.md](../chapters/chapter-four-sequencer/views.md)
{% endcontent-ref %}

## XML

**XML** is a file format used to encode program data. XML is human-readable and machine-readable making it easier to decipher if needed. Most data in xLights is saved in XML format.

* "xlights\_networks.xml" - XML file containing your controllers.
* "xlights\_rgbeffects.xml" - XML file containing Model Settings, Groups, Views, Perspectives, and Color Manager Data.
* "xlights\_effectpresets.json" - the Effect Presets. This file is in JSON format, not XML. In older shows the presets are in "xlights\_rgbeffects.xml".
* "xlights\_keybindings.xml" - XML file containing Keyboard Shortcuts data.

## XSQ

**XSQ** is a file extension used by xLights for sequencing files. The XSQ file is encoded in XML format.

* "sequence\_name.xsq" - XSQ file containing Sequencing data.

## XSQZ

**XSQZ** is the file extension of an xLights sequence package. It is one file with the sequence, the media it uses, and the layout. Use it to give a sequence to someone else, or to import it into another show.

## xSchedule

**xSchedule** is a show player from the xLights team. It is a separate program that you download and install yourself. It is not installed with xLights, and it does not run on the iPad. The user can create song playlists and schedule when to play the playlists. There is a built-in web interface for show control from your smartphone or tablet. See the xSchedule manual for more information.

## Zig Zag

**Zig-Zag** is the number of 'folds' in a string of lights. This can normally be defined in the controller or xLights, but it is recommended to use xLights when possible.

## Zoom Room

The **Zoom Room** is an online meeting room with audio and video, where users can meet for technical support. Open it with **Help > Zoom Room Help**. Participants can share their computer's desktop for remote assistance. A microphone is recommended, so that other participants can talk you through the issue. It is also possible to use your phone and call in for audio only assistance. There is an "Official" US meeting every Wednesday at 8pm EST, and an Australian meeting every Friday at 8pm AEST. The Zoom Room is open 24/7 and can be used anytime for tech support questions.
