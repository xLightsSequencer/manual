# Linux

## Downloading xLights

The latest AppImage release of xLights for Linux can be found at the following link:

[https://github.com/xLightsSequencer/xLights/releases](https://github.com/xLightsSequencer/xLights/releases)

You can also download the source from [https://github.com/xLightsSequencer/xLights](https://github.com/xLightsSequencer/xLights) and compile it as described in the included README.linux file. Once the packages listed there are installed, `make` builds xLights and `sudo make install` installs it.

## Installing xLights

#### AppImage Builds

1. The AppImage is built on Ubuntu 24.04, for 64-bit (x86\_64) PCs. Use Ubuntu 24.04 or later, or another distribution that is at least as recent.
2. Download the latest "xLights-20xx.xx-x86\_64.AppImage" file from:
   1. [https://github.com/xLightsSequencer/xLights/releases](https://github.com/xLightsSequencer/xLights/releases)
3. Make the AppImage file executable (for example `chmod +x ./xLights-20xx.xx-x86_64.AppImage`), and then run the file directly.

#### Snap Package

A snap package (`xlights_20xx.xx_amd64.snap`) is attached to the same releases. New releases are not sent to the Snap Store, so download the file from GitHub and install it by hand:

```
sudo snap install --dangerous ./xlights_20xx.xx_amd64.snap
```

`--dangerous` is needed because the file doesn't come from the Snap Store. The snap can only use folders in your home folder. To let it use removable drives as well, run `sudo snap connect xlights:removable-media`. Unless you prefer snaps, use the AppImage.

## Useful Packages

xLights runs without these, but some features need them. The commands are for Ubuntu.

| For | Install |
| --- | --- |
| Finding controllers such as WLED on your network | `sudo apt-get install avahi-daemon` |
| GPU rendering, with Intel or AMD graphics (for NVIDIA, the NVIDIA driver has what is needed) | `sudo apt-get install libvulkan1 mesa-vulkan-drivers` |
| Hardware video decoding, with Intel or AMD graphics | `sudo apt-get install intel-media-va-driver mesa-va-drivers` |

The settings **GPU Rendering** and **Hardware Video Decoding** are in **File > Preferences**, on the [Other](../chapter-five-menus/file/settings/other.md) page.

## Updating

xLights looks for a new version when it starts, and when you choose **Help > Check for Updates**. **Download** gets the new AppImage and shows where it was saved. Make it executable and use it in place of the old one. See [Upgrade](backup.md).

## Installing Queen Mary Vamp Plugins

The Vamp plugins are optional. They add more ways to make timing tracks from your music, such as bars, beats and notes.

1. Open a sequence that has music.
2. In the **Sequencer**, right-click the heading of a timing track and choose **Add Timing Track**.
3. Under **Type**, choose **Download Queen Mary Vamp plugins for audio analysis** and click **OK**. Your browser opens [https://www.vamp-plugins.org/pack.html](https://www.vamp-plugins.org/pack.html).
4. Download the plugin installer for Linux, make the file executable, and run it.
5. Close xLights and open it again. The plugins are now in the **Type** list.
