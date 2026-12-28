# iPad

xLights for iPad is a separate version of xLights, made for touch. It uses the same show folder and the same sequence files as the desktop version. You can sequence, change your layout, set up controllers, test your lights and play your show from it.

## What You Need

* An iPad with iPadOS 26 or later. There is no iPhone version.
* To send data to your lights: controllers on the same network as the iPad. The iPad can't use USB or serial (DMX, LOR) adapters.

## Install from the App Store

1. On the iPad, open [xLights in the App Store](https://apps.apple.com/us/app/xlights/id1137297689), or search for "xLights" in the App Store.
2. Install it, then tap the xLights icon to start it.

The App Store keeps xLights up to date.

## First Start

The first time you start xLights, **Settings** opens so that you can set the show folder. If you close it, tap **Set Up Show Folder…**.

![First start of xLights on the iPad, with the Set Up Show Folder button](<../../.gitbook/assets/ipad-first-launch.png>)

* **You already have a show:** copy the whole show folder, with its media, to iCloud Drive or to the iPad with the **Files** app. Then tap **Choose Show Folder…** and pick the folder that has `xlights_rgbeffects.xml` in it, not the folder above it.
* **You are starting a new show:** tap **Use Default Show Folder**. In the Files app, this folder is in **On My iPad > xLights**. You can also tap **Choose Show Folder…** and pick an empty folder.

Tap **Done** when the show folder is set. If iPadOS later forgets the permission for the folder, xLights asks you to pick it again.

[Show Folder and Settings](../chapter-seven-ipad/show-folder-and-settings.md) explains the other settings.

## Permissions

iPadOS asks you to allow these the first time they are needed:

| Permission | What xLights uses it for |
| --- | --- |
| Local network | Finding controllers, uploading to them, testing, and sending data to your lights. It is also used to edit a sequence together with other people. **Allow this one**, or xLights can't reach your controllers. |
| Camera | Making a model by filming your lights. The pictures stay on your iPad. |
| Speech recognition | Making a lyric timing track from the singing. The audio stays on your iPad. |

If you refused one by mistake, open the iPad's own **Settings** app, find xLights in the list of apps, and turn it on.

## What Is Different

The iPad can't do everything that the desktop version can. For example, it has no Vamp plugins, no scripts and no upload to some brands of controllers. See [Windows, Mac, Linux and iPad Differences](platform-differences.md) for the list, and [xLights for iPad](../chapter-seven-ipad/README.md) for how to use the app.
