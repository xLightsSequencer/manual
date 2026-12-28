# Windows, Mac, Linux and iPad Differences

xLights works almost the same on Windows, Mac and Linux. The iPad app is a separate version made for touch, with the same effects and the same files. This page lists where they differ.

## Which Version to Use

Use a Windows, Mac or Linux computer if you want every feature. The iPad is good for sequencing away from your desk, and for working on your layout and testing lights in the yard. You can use both with the same show folder.

| | Windows | Mac | Linux | iPad |
| --- | --- | --- | --- | --- |
| Sequencing and rendering | Yes | Yes | Yes | Yes |
| Layout and controller setup | Yes | Yes | Yes | Yes |
| Output to network controllers | Yes | Yes | Yes | Yes |
| Output to USB and serial adapters (DMX, LOR) | Yes | Yes | Yes | No |
| Upload to FPP and WLED | Yes | Yes | Yes | Yes |
| Upload to other brands of controllers, such as Falcon, Advatek and HinksPix | Yes | Yes | Yes | No |
| Vamp plugins | Yes | Yes | Yes | No |
| Lua and Python scripts | Yes | Yes | Yes | No |
| Command line | Yes | Yes | Yes | No |
| Shared editing on a local network (beta) | Yes | Yes | Yes | Yes |
| Shared editing over SharePlay (beta) | No | Yes | No | Yes |
| SpaceMouse in the 3D layout | Yes | Yes | No | No |
| **Classify Audio** | No | Yes | No | Yes |

## Installing and Updating

| | Get it from | Updates |
| --- | --- | --- |
| Windows | [Microsoft Store](https://apps.microsoft.com/detail/9PGTCKZNKJ2G), or the installer (.exe) | The Store. With the installer: **Help > Check for Updates** |
| Mac | [App Store](https://apps.apple.com/us/app/xlights/id1137297689) | The App Store |
| Linux | [AppImage from GitHub](https://github.com/xLightsSequencer/xLights/releases) | **Help > Check for Updates** |
| iPad | [App Store](https://apps.apple.com/us/app/xlights/id1137297689) | The App Store |

The pages [Windows](windows.md), [MacOS](macintosh.md), [Linux](linux.md) and [iPad](ipad.md) have the steps.

## Keys, Mouse and Touch

This manual gives the Windows and Linux keys. On a Mac, use these instead:

| Windows and Linux | Mac |
| --- | --- |
| **Ctrl** | **Cmd** (Command) |
| **Alt** | **Option** |
| **Shift** | **Shift** |
| **F1** to **F12** | The same key. On many Mac keyboards you have to hold **fn** as well. |
| Right-click | Right-click, two-finger click on a trackpad, or **Control**-click |

**Mark Spot** and **Return to Spot** also work with the **Control** key on a Mac: **Control+.** and **Control+/**.

You can see and change the shortcuts in **File > Key bindings**. See [Keyboard Shortcuts](../../appendicies/keyboard-shortcuts.md).

On the iPad, touch and hold where you would right-click. With a keyboard attached to the iPad, many Mac shortcuts work, such as **Cmd+S** to save and the space bar to play and stop. **Help > Key Bindings…** on the iPad lists them. They can't be changed.

## Menus and Preferences

| | Windows and Linux | Mac | iPad |
| --- | --- | --- | --- |
| Preferences | **File > Preferences** (**Ctrl+,**) | In the **xLights** menu (**Cmd+,**) | **Settings**: the folder button with a gear, above the list of sequences |
| Saving a change | Click **OK**. **Cancel** drops all changes. | Changes apply at once. Just close the window. | Tap **Done**. |
| Quit | **File > Quit** (**Alt+F4**) | In the **xLights** menu (**Cmd+Q**) | Not needed |
| About | **Help > About** | In the **xLights** menu | **Help > About xLights…** |

![Preferences dialog on Windows, with the list of pages on the left and OK and Cancel at the bottom](<../../.gitbook/assets/preferences-windows.png>)

![Preferences window on a Mac, with the pages in a toolbar at the top and no OK or Cancel](<../../.gitbook/assets/preferences-mac.png>)

A few settings are only shown where they do something:

* **Suppress Dark Mode** (**Colors** page): Windows only.
* **Shaders on Background Threads** and **Video Decoder** (**Other** page): Windows only.
* **Preview Graphics (restart required)** (**Other** page): Windows and Linux.

## Folder Permission

* **Windows and Linux:** xLights can open any folder that you can open.
* **Mac:** xLights can only use folders that you have picked in xLights. See [Let xLights Use Your Folders](macintosh.md#let-xlights-use-your-folders).
* **iPad:** xLights can only use folders that you have picked. They can be in iCloud Drive, on the iPad, or in another place that the Files app shows.

On a Mac and an iPad, files that are only in iCloud are downloaded when xLights needs them. This can take a while the first time.

## Controllers

**Serial ports.** The name of the port for a USB or serial adapter depends on the system:

| | Port names |
| --- | --- |
| Windows | `COM1`, `COM2` and so on. From `COM10` up, the list shows `\\.\` before the name. `COM1` to `COM20` are always in the list, even when nothing is plugged in. |
| Mac | Names that start with `/dev/cu.` |
| Linux | `/dev/ttyUSB0`, `/dev/ttyACM0`, `/dev/ttyS0`, `/dev/ttyAMA0` and so on |
| iPad | None |

If you move a show to another system, choose the port again. On Linux, your user account may need permission to use the port. On Ubuntu, that means being a member of the `dialout` group.

**Checking if a controller is there.** Windows sends the controller a ping. On a Mac and on Linux, xLights opens the web page of the controller instead. A controller without a web page can therefore show as not responding on a Mac or Linux, although it works.

**Upload on the iPad.** The iPad uploads to controllers with open-source firmware, such as FPP and WLED. For other brands, use the desktop version.

## Graphics, Video and Audio

| | Windows | Mac | Linux |
| --- | --- | --- | --- |
| Drawing the previews | OpenGL or Vulkan | Metal | OpenGL or Vulkan |
| **GPU Rendering** | Vulkan | Metal | Vulkan |
| Export of uncompressed .avi video | Yes | No | Yes |

* **GPU Rendering** is on by default, and is only shown if your graphics card can be used.
* **Preview Graphics** is best left on **Auto**. xLights then uses OpenGL, and uses Vulkan only when OpenGL would have to run without your graphics card.
* All systems, including the iPad, can export .mp4 and .mov video.
* xLights plays sound on the default sound output of your system.
* The same music can give slightly different timing marks on a Mac than on Windows and Linux, because the audio is analyzed at a different sample rate.

**Sleep during a show.** On a Mac, xLights keeps the computer awake while output to lights is on, and an iPad stays awake while a sequence plays. On Windows and Linux it doesn't: turn off sleep in the system settings before a long show.

## Where Settings and Logs Are Kept

Your show is in the show folder. The preferences and logs of xLights itself are kept here:

| | Settings | Logs |
| --- | --- | --- |
| Windows | `%APPDATA%\xLights` | `%APPDATA%\xLights\Logs` |
| Mac (App Store) | `~/Library/Containers/org.xlights/Data/Library/Application Support/xLights` | `~/Library/Containers/org.xlights/Data/Library/Logs` |
| Linux (AppImage) | `~/.config/xLights` | `~/.local/state/xLights` |
| iPad | Inside the app | Inside the app |

You don't have to look for the logs: **Tools > View Log** shows the log, and **Tools > Package Log Files** (**Package Logs…** on the iPad) puts everything needed for a problem report in one file.

## Only on the Mac

* **File > Revert To...** goes back to the last saved version of the open sequence, or to an earlier version that macOS has kept. The iPad has **File > Revert to Last Saved…**, without the earlier versions.
* **File > Open New xLights Instance** starts a second copy of xLights.

## Not on the iPad

These need the desktop version:

* USB and serial output, and upload to controllers other than FPP, WLED and similar
* Vamp plugins. **Audio Onsets**, **Audio Tempo** and **Audio Chords** do work.
* Lua and Python scripts, and the command line
* Data layers in the sequence settings
* **Generate Custom Model**, **Generate Moving Head Effects**, **Convert** and **Prepare Audio** in the **Tools** menu
* Saved perspectives and window layouts
* The AC toolbar
* Changing key bindings
* **Color Replace**, the **Shift** commands and the Command Palette
* Making [effect symbols](../chapter-four-sequencer/effect-symbols.md) and linking effects to them
* **Alternate Backup**
* Filtering the rows in the sequencer, and **Mark Spot** and **Return to Spot**
* Printing wiring views, and exporting them as DXF

## Using One Show on Several Devices

All versions read and write the same files.

* Put the show folder in iCloud Drive, or another shared place that all your devices can open.
* Keep music, pictures and videos inside the show folder, so that they are found on every device.
* Save and close the sequence on one device before you open it on the next, and give the cloud service time to copy the files.
