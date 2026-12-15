# FPP Connect

## FPP Connect

![FPP Connect Dialog](<../../../.gitbook/assets/fpp-connect-dialog.png>)

The FPP Connect dialog (Tools → FPP Connect) uploads your show to one or more Falcon Player (FPP) devices. A device can be a show player, a MultiSync remote, or a bridge. It can receive the sequences (and their audio or video), your channel inputs and outputs, your model definitions for the Display Testing page, and the UDP output list that tells a player where to send pixel data. FPP Connect also lists other supported controllers, such as Falcon V4/V5 boards and ESPixelStick, and uploads sequences to them in the file format they support.

On startup, xLights discovers the FPP devices on your network. If one is missing, click **Add FPP** and enter its IP address, or click **Re-Discover** to search again.

{% hint style="warning" %}
**Several options here rewrite settings on the device and restart FPP's player service (fppd), which interrupts a running show.** UDP Out, Upload Outputs and Models can all do this. Before an upload, check what each row will send, and do not upload while the show is running.
{% endhint %}

## The device list

![List of FPP Devices](<../../../.gitbook/assets/fpp-connect-device-list.png>)

Each row is one device. The choices you make for a device are remembered for that device (by its serial number) and are loaded the next time you open the dialog.

| Column | What it does |
| --- | --- |
| **Upload** | Includes this device in the upload. If it is unticked, nothing is sent to it. |
| **HostName/IP Address** | The device's host name and current IP address. Right-click the heading to sort by host name or by IP address. |
| **Mode** | The FPP mode: player, remote, bridge and so on. "w/multisync" is added when MultiSync is enabled. |
| **Media** | Uploads the sequence's audio (MP3, WAV) or video file. Only the device that plays the audio needs it. |
| **UDP Out** | Uploads the player's list of network outputs (E1.31, ArtNet, DDP). See below. |
| **Add Proxies** | Adds proxy entries (FPP 8 and later) on this device for the controllers in xLights whose FPP Proxy field names it. It only adds entries. |
| **Upload Outputs** | Uploads the outputs of the device itself, taken from xLights: the pixel ports of a cape or hat, LED panels, virtual matrix and serial outputs. Fppd may be restarted. This column was called **Pixel Hat/Cape** in older versions. |
| **FSEQ Type** | The sequence file format to upload. See below. |
| **Models** | Uploads model definitions for FPP's Display Testing page and overlays. See below. |
| **Playlist** | For players. Adds each uploaded sequence that is not already in the chosen playlist to the end of it. Sequences are never removed or reordered. |
| **Description** and **Version** | Information from the device: the description from its network settings, and its FPP version. |

![Upload Enable Column](<../../../.gitbook/assets/fpp-connect-upload-column.png>)

Right-click a heading for shortcuts: **Upload** and **Upload Outputs** offer Select All and Deselect All (Upload can also select the devices on a given subnet), **Media** offers Deselect All, and **HostName/IP Address** sorts the list by host name or IP address.

### UDP Out

![UDP Out](<../../../.gitbook/assets/fpp-connect-udp-out.png>)

UDP Out controls whether xLights replaces the device's **Output to Other Controllers** list (the E1.31, ArtNet and DDP outputs).

* **None**: the device's existing output list is left exactly as it is.
* **All**: the whole list is replaced with one row for every Ethernet controller in your xLights Setup tab. A row is switched on if the controller is Active in xLights, and off if not. The sparse channel range of the sequence is widened to include these outputs, and fppd is restarted.
* **Proxied**: the same as All, but only for the controllers whose FPP Proxy field in xLights names this device. Use it on a device that acts as a proxy to other controllers, such as an F16V3.

If a device has no saved choice and is the only player on the network, xLights starts with **All**. Check the column before your first upload.

{% hint style="danger" %}
**Use None on a player whose MultiSync remotes play their own copy of the sequence.** With All, the player starts sending live pixel data to every Active controller again, including the remotes that already play their own file, which can cause flashing or black frames. Set All only on a player that really does send the pixel data to the other controllers over the network.
{% endhint %}

### FSEQ Type

![FSEQ Version Selector](<../../../.gitbook/assets/fpp-connect-fseq-type.png>)

The choices depend on the device. The common ones are:

* **V1**: required by FPP 2.5 and older, and the only format some controllers accept.
* **V2 zstd**: compressed. FPP 2.6 and newer.
* **V2 Sparse/zstd**: compressed, and holds only the channel ranges the device outputs. **This is recommended**, unless your device does not support it. Use it on remotes, and on a player when its UDP Out is None (the player then holds only the channels of its own outputs).
* **V2 Sparse/Uncompressed**, and for Falcon and some other boards **V2 zlib**, **V2 Sparse/zlib** and **V2 Uncompressed**.

Because a sparse file keeps only the channels of its own device, upload to every device that plays pixels from a local file.

### Models

![Models](<../../../.gitbook/assets/fpp-connect-models.png>)

The Models choice uploads the model definitions xLights knows to FPP, for its Display Testing page and pixel overlays.

* **None**: nothing is sent.
* **All**: every model.
* **Local**: only the models on this device's own controller.

It is usually not needed to play a show. Fppd restarts if anything changed, and newer versions warn you when the models already on the device are out of date.

### Media

![Media Upload Column](<../../../.gitbook/assets/fpp-connect-media-column.png>)

If the Media checkbox is ticked, xLights uploads the media for each selected sequence. On a MultiSync setup tick it only on the device that plays the audio.

### Playlist

![PlayList Drop-Down](<../../../.gitbook/assets/fpp-connect-playlist.png>)

Choose an existing FPP playlist on a player to add the uploaded sequences to. Sequences already in the playlist are left where they are.

## Choosing the sequences

![Sequence Selection](<../../../.gitbook/assets/fpp-connect-sequence-list.png>)

The list at the bottom shows the FSEQ files found in the folder chosen by **Folder**. **Filter** chooses between a *Recursive Search* of the sub-folders and *Only Current Directory*. Tick the sequences to upload; the number selected is shown next to the Folder choice. If a sequence has audio and Media is ticked for a device, the audio is uploaded too.

![Right-click menu](<../../../.gitbook/assets/fpp-connect-sequence-menu.png>)

The right-click menu on the list has Select All, Clear Selections, Select Highlighted, Deselect Highlighted, Select Batch Render (the sequences from the last Batch Render) and Select Failed Uploads (the ones that failed last time).

## Uploading

![Add FPP, Upload, and Close Buttons](<../../../.gitbook/assets/fpp-connect-buttons.png>)

* **Add FPP** adds a device by IP address.
* **Re-Discover** searches the network again.
* **Keep Open** keeps the dialog open after an upload, so you can upload again.
* **Upload** sends everything selected to every device whose Upload box is ticked. A progress window lists what was sent to each device, for example "Sent playlist, UDP outputs, models".
* **Close** closes the dialog without uploading.

## Typical setups

| Setup | Upload | Media | UDP Out | Upload Outputs | FSEQ Type |
| --- | --- | --- | --- | --- | --- |
| One player that sends live pixel data to your controllers | Player | Player | **All** | As needed | V2 Sparse/zstd |
| A player with MultiSync remotes that each play their own sequence | Player and every remote | Only the device that plays the audio | **None** on all devices | On remotes with pixel ports | V2 Sparse/zstd on remotes |
| A remote that is a proxy to other controllers (such as an F16V3) | That device | Off | **Proxied** | As needed | V2 Sparse/zstd |

### Check before and after an upload

* Before you click Upload, a player that uses MultiSync should show **player w/multisync** in the Mode column.
* After the upload, check the progress window. If the line for a player that should not send pixel data contains "UDP outputs", its UDP Out was All, and the outputs to your remotes may need switching off again in FPP.
