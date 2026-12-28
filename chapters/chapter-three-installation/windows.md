# Windows

## Microsoft Store (Recommended)

1. Open [xLights in the Microsoft Store](https://apps.microsoft.com/detail/9PGTCKZNKJ2G), or search for "xLights" in the Microsoft Store app.
2. Install it.
3. Start xLights from the Start menu.

The Store keeps xLights up to date. You need a PC with 64-bit Windows 10 (version 1809 or later) or Windows 11.

{% hint style="warning" %}
**Error 0xc0000142 when xLights starts:** the 2026.24 version from the Microsoft Store could not start. This is fixed in 2026.25. Open the **Library** page in the Microsoft Store and update xLights, or use the installer below.
{% endhint %}

### Store or Installer?

Both are the same program and use the same show folder. Choose the installer (.exe) if:

* you can't use the Microsoft Store, for example on a work computer or with an older Windows;
* you want to choose the folder that xLights is installed in;
* you want to decide yourself when to update, or go back to an earlier version.

| | Microsoft Store | Installer (.exe) |
| --- | --- | --- |
| Windows version | Windows 10 version 1809 or later, 64-bit | Windows 8 or later, 64-bit |
| Updates | By the Store | xLights tells you and offers the download |
| Program folder | Chosen by Windows | Yours to choose |
| Vamp plugins | xLights downloads and installs them | xLights downloads their installer, and you run it |

## Downloading xLights

The installer for the latest release is at [https://xlights.org/releases/](https://xlights.org/releases/). It is also on the [GitHub releases page](https://github.com/xLightsSequencer/xLights/releases), with earlier versions. The file is named `xLights64_` followed by the version, for example `xLights64_2026_24.exe`.

## Installing xLights <a href="#installing" id="installing"></a>

1. Download the installer and save it to any location on your Windows PC.
2. Double-click the downloaded file. The xLights setup window opens.
3. Select the destination location. Leave it as it is to upgrade to a new release. Click **Next**.
4. If setup asks for a Start menu folder, click **Next**. Then choose whether you want a desktop icon, and click **Next** again.
5. Check the summary and click **Install**.
6. On the last page, leave **Launch application** ticked to start xLights right away, and click **Finish**.

![Setup window, Select Destination Location, with the folder C:\Program Files\xLights](<../../.gitbook/assets/image (934).png>)

![Setup window, Ready to Install, with the program folder, the Start menu folder and the desktop icon in the summary](<../../.gitbook/assets/install2.png>)

By default, xLights is installed in the `xLights` folder in your Program Files folder (`C:\Program Files\xLights\`). The installer also adds what xLights needs to run, such as the Microsoft Visual C++ runtime, the lyric dictionaries and the controller definitions. You don't have to download those yourself.

When you download the installer, some browsers and virus scanners may flag the file, and either block the download or ask you to confirm that you really want it.

{% hint style="warning" %}
Don't put your show folder inside Program Files. Use a folder in your Documents, or on another drive.
{% endhint %}

After either way of installing, double-clicking a sequence (.xsq) or a packaged sequence (.xsqz) opens it in xLights.

### Winget

xLights is available in the winget package manager. Run this command in Terminal to install it:

```
winget install --id xLightsSequencer.xLights
```

This runs the installer (.exe) for you, so updates work the same way as with the installer.

### Windows On ARM

xLights works with the x64 emulation in Windows on ARM. To work correctly, an OpenGL on DirectX 12 driver needs to be installed. Link to the Microsoft Store: [https://apps.microsoft.com/detail/9nqpsl29bfff?hl=en-us\&gl=US\&ocid=pdpshare](https://apps.microsoft.com/detail/9nqpsl29bfff?hl=en-us\&gl=US\&ocid=pdpshare)

### Installing Queen Mary Vamp Plugins

The Vamp plugins are optional. They add more ways to make timing tracks from your music, such as bars, beats and notes. Get them from inside xLights:

1. Open a sequence that has music.
2. In the **Sequencer**, right-click the heading of a timing track and choose **Add Timing Track**.
3. Under **Type**, choose **Download Queen Mary Vamp plugins for audio analysis** and click **OK**.
4. With the Microsoft Store version, xLights downloads and installs the plugins. With the installer version, your browser downloads the plugin installer: run it.
5. Close xLights and open it again. The plugins are now in the **Type** list.

If the download doesn't work, get the plugins from [https://www.vamp-plugins.org/pack.html](https://www.vamp-plugins.org/pack.html).
