# Macintosh

### Downloading xLights

xLights for the Mac is in the Mac App Store:

[https://apps.apple.com/us/app/xlights/id1137297689](https://apps.apple.com/us/app/xlights/id1137297689)

The link opens a page in your browser, with a button that takes you to xLights in the App Store.

{% hint style="info" %}
xLights runs on Macs with Apple silicon (M1 and later) and on Intel Macs.
{% endhint %}

{% hint style="info" %}
xLights needs macOS 12 (Monterey) or later.
{% endhint %}

## Apple App Store Method

You can also search for "xlights" in the App Store on your Mac.

![App Store search field with xlights typed in](<../../.gitbook/assets/image (758).png>)

Download xLights by clicking the **Get** button.

![xLights in the App Store search results, with the Get button](<../../.gitbook/assets/image (844).png>)

Click the **Install** button. The App Store may ask for your Apple Account password.

![xLights in the App Store search results, with the Install button](<../../.gitbook/assets/image (1043).png>)

After installing, xLights is in your **Applications** folder. The App Store keeps it up to date, so there is no **Check for Updates** in xLights on a Mac.

## Let xLights Use Your Folders

macOS only lets xLights use folders that you have picked in xLights itself. Windows and Linux don't have this step.

* Pick your show folder with **File > Select Show Folder**. xLights remembers the permission, and it covers everything inside the folder.
* Keep music, pictures and videos inside the show folder, or add their folder as a media folder. See [Show Directory](../chapter-four-set-up/directories.md).
* If **Select Show Directory** opens when you double-click a sequence in the Finder, xLights doesn't have permission for the show folder of that sequence yet. Pick that same folder.
* If media can't be found after you moved your show to another Mac, pick the media folder again.

{% hint style="warning" %}
Don't give xLights **Full Disk Access** in System Settings. It isn't needed, and xLights warns you at every start if it is on.
{% endhint %}

## Permissions

macOS may ask you to allow these the first time they are needed:

| Permission | What xLights uses it for |
| --- | --- |
| Local network | Finding controllers, uploading to them and sending data to your lights. **Allow this one**, or xLights can't reach your controllers. |
| Camera | Making a custom model by filming your lights |
| Downloads folder | Sequences and lyrics that you download in xLights |
| Removable and network volumes | FPP Connect, when it writes to a USB drive, an SD card or a shared drive |
| Speech recognition | Making a lyric timing track from the singing. The audio stays on your Mac. |

If you refused one by mistake, turn it on in **System Settings > Privacy & Security**.

## Installing QM Vamp Plugin

The Queen Mary Vamp plugins are optional. They add more ways to make timing tracks from your music, such as bars, beats and notes. The steps are the same for Apple silicon and Intel Macs:

1. Open a sequence that has music.
2. In the **Sequencer**, right-click the heading of a timing track and choose **Add Timing Track**.
3. Under **Type**, choose **Download Queen Mary Vamp plugins for audio analysis** and click **OK**. Your browser opens [https://www.vamp-plugins.org/pack.html](https://www.vamp-plugins.org/pack.html).

   ![Add Timing Track window with Download Queen Mary Vamp plugins for audio analysis chosen under Type](<../../.gitbook/assets/mac-add-timing-track-vamp.png>)

4. Download the plugin pack for the Mac, open the downloaded .dmg file and run the installer in it.
5. Close xLights and open it again. The new timing track options are now in the **Type** list.
