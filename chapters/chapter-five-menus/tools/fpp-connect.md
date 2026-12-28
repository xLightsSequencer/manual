# FPP Connect

## FPP Connect

![The FPP Connect window with five devices and twelve sequences](<../../../.gitbook/assets/fpp-connect-dialog.png>)

**Tools > FPP Connect** uploads your show to one or more Falcon Player (FPP) devices. A device can be a show player, a MultiSync remote, or a bridge. It can receive the sequences (and their audio or video), your channel inputs and outputs, your model definitions for the Display Testing page, and the UDP output list that tells a player where to send pixel data. FPP Connect also lists other supported controllers, such as Falcon V4/V5 boards, Genius controllers and ESPixelStick, and uploads sequences to them in the file format they support.

Render and save your sequences first: only sequences with an `.fseq` file can be uploaded.

When the window opens, xLights looks for the FPP devices on your network. If one is missing, click **Add FPP** and enter its IP address or host name, or click **Search Again**.

To upload to one device only, right-click its controller on the **Controllers** page of the **Layout** tab and choose **FPP Connect**. The window then lists just that device. The **FPP Connect** button on that page opens the whole window.

{% hint style="info" %}
**iPad:** FPP Connect is under **Tools > FPP Connect...**. It lists only FPP and ESPixelStick devices, chooses the FSEQ type itself, and everything is off the first time. See [Send Sequences to an FPP](../../chapter-seven-ipad/controllers-and-playback.md#send-sequences-to-an-fpp).
{% endhint %}

{% hint style="warning" %}
**Several options here rewrite settings on the device and can restart FPP's player service (fppd), which interrupts a running show.** This applies to **UDP Out**, **Upload Outputs** and **Models**. Before an upload, check what each row will send, and do not upload while the show is running.
{% endhint %}

## The device list

![The list of devices, with a player, a remote and three other devices](<../../../.gitbook/assets/fpp-connect-device-list.png>)

Each row is one device. After an upload without problems, xLights remembers the choices for each device, even if its IP address changes later. The playlist is not remembered: choose it each time. The same goes for the FSEQ type of Genius and PowerDMX controllers.

| Column | What it does |
| --- | --- |
| **Upload** | Includes this device in the upload. If it is unticked, nothing is sent to it. |
| **Host Name/IP Address** | The device's host name and current IP address. Click one to open the device's web page. |
| **Mode** | The FPP mode, such as player or remote. A player shows **player w/multisync** when MultiSync is enabled. |
| **Media** | Uploads the sequence's audio (MP3, WAV) or video (MP4) file. Only the device that plays the audio needs it. |
| **UDP Out** | Uploads the player's list of network outputs (E1.31, ArtNet, DDP). See [UDP Out](#udp-out). |
| **Add Proxies** | Adds proxy entries on this device for the controllers in xLights whose **FPP Proxy IP/Hostname** names it. It only adds entries. Ticked at first if a controller names this device. |
| **Upload Outputs** | Uploads the inputs and outputs of the device itself, taken from xLights: the pixel ports of a cape or hat, LED panels, virtual matrix and serial outputs. The device must be a controller in xLights with the same IP address. Fppd may be restarted. |
| **FSEQ Type** | The sequence file format to upload. See [FSEQ Type](#fseq-type). |
| **Models** | Uploads model definitions for FPP's Display Testing page and overlays. See [Models](#models). |
| **Playlist** | For players. Adds each uploaded sequence that is not already in the playlist to the end of it. Sequences are never removed or reordered. |
| **Description** and **Version** | Information from the device: the description from its network settings, and its FPP version. |

A device that shows one of these words under **FSEQ Type** cannot be ticked:

* **Unsupported**: its FPP version is too old. FPP Connect needs FPP 7.1 or later (or 6.3.3 or later with some licensed capes). Update FPP on the device.
* **Unavailable**: the controller is set to **xLights Only** in xLights, but it did not answer. You also see this if you opened the window for one controller and xLights did not find an FPP or another supported device there. Check that it is switched on and on this network.

![The right-click menu of the Upload heading](<../../../.gitbook/assets/fpp-connect-upload-column.png>)

Right-click a heading for shortcuts:

* **Upload**: **Select All**, **Deselect All**, **Sort**, and **Select Subnet**, which ticks only the devices on the subnet you choose.
* **Host Name/IP Address**: **Sort by HostName** or **Sort by IP Address**.
* **Media**: **Deselect All**.
* **Upload Outputs**: **Select All** and **Deselect All**.

### UDP Out

![The UDP Out list open: None, All and Proxied](<../../../.gitbook/assets/fpp-connect-udp-out.png>)

UDP Out controls whether xLights replaces the device's **Output to Other Controllers** list (the E1.31, ArtNet and DDP outputs).

* **None**: the device's existing output list is left exactly as it is.
* **All**: the whole list is replaced with the Ethernet controllers on the **Controllers** page of the **Layout** tab. A controller's row is switched on if it is set to [Active](../../chapter-four-set-up/lighting-networks/README.md#active), and off if it is **Inactive** or **xLights Only**. A sparse sequence file then also holds the channels of the active controllers. FPP 8 and older restart fppd.
* **Proxied**: the same as All, but only for the controllers whose **FPP Proxy IP/Hostname** in xLights names this device. Use it on an FPP that passes data on to other controllers, such as an F16V3.

If a device has no saved choice, xLights starts with **All** when it is the only player on the network, with **Proxied** when it is the FPP proxy of a controller in xLights, and otherwise with **None**. Check the column before your first upload.

{% hint style="danger" %}
**Use None on a player whose MultiSync remotes play their own copy of the sequence.** With All, the player starts sending live pixel data to every **Active** controller, including remotes that already play their own file, which can cause flashing or black frames. Setting those remotes to **xLights Only** on the **Controllers** page switches their rows off. Set All only on a player that really does send the pixel data to the other controllers over the network.
{% endhint %}

### FSEQ Type

![The FSEQ Type list open, with V2 Sparse/zstd chosen](<../../../.gitbook/assets/fpp-connect-fseq-type.png>)

The choices depend on the device. For an FPP they are:

* **V1**: the old format, not compressed. The files are large.
* **V2 zstd**: compressed, with all channels.
* **V2 Sparse/zstd** (the default): compressed, and holds only the channel ranges the device outputs. **This is recommended.** Use it on remotes, and on a player when its UDP Out is None (the player then holds only the channels of its own outputs).
* **V2 Sparse/Uncompressed**: only the channels the device outputs, not compressed.

Falcon V4/V5 boards and some other controllers have **V2 zlib**, **V2 Sparse/zlib** and **V2 Uncompressed** instead of the zstd choices. An ESPixelStick has no list: xLights shows the format it will use.

Because a sparse file keeps only the channels of its own device, upload to every device that plays pixels from a local file.

### Models

![The Models list open: None, All and Local](<../../../.gitbook/assets/fpp-connect-models.png>)

The Models choice uploads the model definitions xLights knows to FPP, for its Display Testing page and pixel overlays.

* **None** (the default): nothing is sent.
* **All**: every model.
* **Local**: only the models on this device's own controller.

It is usually not needed to play a show. Fppd restarts if anything changed.

With **None**, xLights still checks the models it uploaded to the device earlier. If they no longer match your layout, it asks what to do in the message **Outdated Models on FPP**: **Upload Models** sends the current ones, **Leave As Is** changes nothing.

### Media

![Media ticked for the player and not for the remote](<../../../.gitbook/assets/fpp-connect-media-column.png>)

If the **Media** checkbox is ticked, xLights uploads the media for each selected sequence. On a MultiSync setup tick it only on the device that plays the audio. On a Falcon V4/V5 board that is not a remote, it is ticked at first.

### Playlist

![The Playlist box, which only the player has](<../../../.gitbook/assets/fpp-connect-playlist.png>)

Only a player has this box. Choose one of its playlists to add the uploaded sequences to, or type a new name to make a playlist. Sequences already in the playlist are left where they are.

## Choosing the sequences

![The sequence list with four sequences ticked](<../../../.gitbook/assets/fpp-connect-sequence-list.png>)

The list at the bottom shows the FSEQ files found in the folder chosen by **Folder**. **--Show Folder--** is the folder your FSEQ files are saved in, normally the show folder. **Filter** chooses between **Include Subfolders** and **This Folder Only**. Tick the sequences to upload; **Selected** shows how many are ticked. If a sequence has audio and **Media** is ticked for a device, the audio is uploaded too. Click a heading to sort the list. The sequences you uploaded last time are ticked again when you open the window.

If a sequence shows **Cloud only**, its file is stored only in your cloud drive, for example OneDrive. xLights downloads it during the upload, which may take a while.

![The right-click menu of the sequence list, with three rows highlighted](<../../../.gitbook/assets/fpp-connect-sequence-menu.png>)

The right-click menu on the list has **Select All**, **Clear Selections**, **Select Highlighted**, **Deselect Highlighted**, **Select Batch Render** (the sequences from the last Batch Render) and **Select Failed Uploads** (the ones that failed last time). To highlight several rows, click them with **Shift** or **Ctrl** (**Cmd** on a Mac) held down.

## Uploading

![The buttons and checkboxes at the bottom of the window](<../../../.gitbook/assets/fpp-connect-buttons.png>)

* **Add FPP** adds a device by IP address or host name. xLights looks for it again the next time.
* **Search Again** searches the network again.
* **Only Show Configured FPPs** hides the devices that are not part of this show. It keeps your controllers, their FPP proxies and the devices added with **Add FPP**.
* **Keep open after upload** keeps the window open after an upload, so you can read the results and upload again. Otherwise it closes when the upload finishes without problems.
* **Upload** sends everything selected to every device whose Upload box is ticked. The **Upload Progress** window shows a bar for each device and a list of what is done. Open **Controller settings** in that list to see what was sent to each device, for example "Sent playlist, UDP outputs, models". A sequence that is unchanged on the device is not sent again and shows **Already up to date**.
* **Close** closes the window without uploading.

In the **Upload Progress** window, **Cancel** stops the upload, and **Show as Text** shows the results as text that you can copy, for example for a support question.

## Typical setups

| Setup | Upload | Media | UDP Out | Upload Outputs | FSEQ Type |
| --- | --- | --- | --- | --- | --- |
| One player that sends live pixel data to your controllers | Player | Player | **All** | As needed | V2 Sparse/zstd |
| A player with MultiSync remotes that each play their own sequence | Player and every remote | Only the device that plays the audio | **None** on all devices | On remotes with pixel ports | V2 Sparse/zstd on remotes |
| A remote that is a proxy to other controllers (such as an F16V3) | That device | Off | **Proxied** | As needed | V2 Sparse/zstd |

### Check before and after an upload

* Before you click Upload, a player that uses MultiSync should show **player w/multisync** in the Mode column.
* Tick **Keep open after upload**, so that the results stay on the screen. If the line for a player that should not send pixel data contains "UDP outputs", its UDP Out was All or Proxied, and the outputs to your remotes may need switching off again in FPP.
