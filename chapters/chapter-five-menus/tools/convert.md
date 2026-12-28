# Convert

## Convert

Convert turns a sequence file from one program into the format of another. Its most common use is to make the `.fseq` format that a Falcon Player (FPP) on a Raspberry Pi or BeagleBone Black plays.

![Tools menu with Convert highlighted](<../../../.gitbook/assets/tools-menu-convert.png>)

Do not use it to turn a file into an xLights sequence. Use a data layer or the [Import](../import.md) menu for that.

{% hint style="info" %}
**iPad:** Convert is not in the iPad app. Use xLights on a Windows, Mac or Linux computer.
{% endhint %}

Supported formats are:

| Format | Can be read | Can be written |
| --- | --- | --- |
| xLights and FPP sequence | .fseq | .fseq |
| LOR sequence | .lms, .las | .lms or .las |
| LOR clipboard | No | .lcb |
| Lynx Conductor sequence | .seq | .seq |
| Vixen 2.1 sequence | .vix | .vix |
| Vixen 2.1 routine | No | .vir |
| HLS sequence | .hlsIdata | .hlsnc |
| Glediator recording | .gled | No |
| LedBlinky animation | No | .lwax |

A Vixen, Lynx or LOR file cannot be converted into its own format.

![The Convert Sequence Files window](<../../../.gitbook/assets/convert-dialog.png>)

1. Set up your controllers on the **Controllers** page of the Layout tab before you convert. They tell xLights which channel is which. For LOR files, put the LOR networks first, then DMX starting at universe 1.
2. Select **Tools > Convert** and click **Choose Files...**. In the next window, set the file type to the kind of file you have and select one or more files.
3. Select the **Output format**. The default is **xLights and FPP sequence (.fseq)**.

    ![The Output format list](<../../../.gitbook/assets/convert-output-format.png>)
4. Set the options in the table below.
5. Click **Convert**. The messages show what happens.
6. The new file is in your show folder. It has the name of the original and the ending of the new format.

| Option | Description |
| --- | --- |
| **Turn all channels off at the end** | Adds an all-off state at the end, so that no light stays on (default off). Tick it if you are not sure. |
| **List every channel in the messages (LOR and HLS files)** | Shows which xLights channel each channel in the file became (default off). Useful to find missing or shifted channels. |
| **Include channels without effects** | LOR files only. Also converts channels that are empty (default off). |
| **Include channels without a network** | LOR files only. Also converts channels that have no network in the LOR file (default on). |
| **Time resolution** | LOR files only: 25, 50 or 100 ms, which is 40, 20 or 10 frames per second (default 50 ms). Keep 50 ms if you are not sure. |

The LOR options can be changed once you have chosen an LOR file.

With **List every channel in the messages (LOR and HLS files)** ticked, the messages show which xLights channel each LOR channel became:

```
INFO: xLights Channel: 002 = LOR Name: Mega Tree 2
```

Use this to correct the channel mapping, or to see that you still need to add an LOR controller.
