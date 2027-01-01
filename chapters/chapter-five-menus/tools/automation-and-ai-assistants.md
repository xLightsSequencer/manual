# Automation and AI Assistants

## Automation and AI Assistants

Other programs can control xLights while it is running: your own scripts, the `xlDo` command-line tool, and AI assistants such as Claude Code that speak the Model Context Protocol (MCP). An assistant can read your layout and sequences, look at rendered frames, and edit the open sequence live. Each change shows on screen as it is made, and you can undo it. Unless you change the settings, xLights asks you before an assistant edits the open sequence or the layout live.

All of this goes through the **automation port**, which is off until you turn it on.

{% hint style="info" %}
The MCP server is in xLights 2026.17 and later. Edit approval, edit sessions and the agent bar described below are in 2026.22 and later.

**iPad:** the settings have other names there and an assistant can do less. See [On the iPad](#on-the-ipad).
{% endhint %}

### Turning on the automation port

{% tabs %}
{% tab title="Windows" %}

Open **File > Preferences...**, click **Output**, and choose a port under **Automation API**. Click **OK**.

{% endtab %}

{% tab title="Mac" %}

Open **Preferences...** from the **xLights** menu, click **Output**, and choose a port under **Automation API**. It applies at once.

{% endtab %}

{% tab title="iPad" %}

Tap the **Settings** button on the sequence list, then **Automation**, and choose a port for **Automation API**.

{% endtab %}

{% tab title="Linux" %}

Open **File > Preferences...**, click **Output**, and choose a port under **Automation API**. Click **OK**.

{% endtab %}
{% endtabs %}

![The Output page of Preferences, with the automation port set to Port A](<../../../.gitbook/assets/preferences-output.png>)

* **API Port**: **Disabled** (the default) turns automation off. **Port A (49913)** or **Port B (49914)** turns it on. Two copies of xLights running at the same time need different ports. If the port you choose cannot be opened, for example because another program uses it, xLights uses the other port for now. If that one cannot be opened either, automation is off for now. Your choice stays as it is, the list shows **not available** after it, and a message in the status bar says which port is used. The same setting chooses which copy xFade and xSchedule's Jukebox talk to.
* **API Access From**: with **This computer only** (the default), only programs on this computer can connect. **Other computers too** lets every computer on your network connect. They can then read things such as your list of models and controllers without asking.
* **API Edit Approval**: who has to be approved by you before they can change anything.
  * **Auto (web pages and other computers)** (the default): web pages and other computers need your approval for everything that changes anything. Programs on this computer need it only for live editing of the open sequence and layout (see [Approving edits](#approving-edits)), not for the older script commands.
  * **Always**: every program outside xLights needs your approval.
  * **Never**: nobody is asked. This also trusts any web page open in your browser, and, with **Other computers too**, every computer on your network. **Auto is recommended.**

{% hint style="warning" %}
**Auto** trusts the programs on this computer with the older script commands. Without asking, they can add, change and delete effects, open and close sequences, run scripts and upload to controllers. An assistant on this computer can use these commands too. Choose **Always** if you want to be asked about them.

With every choice, even **Always**, a program on this computer can save the sequence and the layout, render, and turn the output to your lights on or off without asking.
{% endhint %}

Lua and Python scripts run from **Tools > Run Scripts** never need approval. See [Run Scripts (Lua and Python)](lua-scripting.md).

### Connecting an AI assistant (MCP)

With the port on, xLights runs an MCP server at:

```
http://127.0.0.1:49913/mcp
```

(use `49914` for Port B). It uses MCP's Streamable HTTP transport: the client sends each request as an HTTP POST. xLights must be running with the port turned on whenever the assistant uses it.

**Claude Code**: in a terminal, in the folder you run Claude Code from:

```
claude mcp add --transport http xlights http://127.0.0.1:49913/mcp
```

`claude mcp list` should then show `xlights` as connected.

**Other MCP clients**: add the same address as an HTTP MCP server in the client's settings.

#### What an assistant can do

The server lists its tools to the assistant, with a description and parameters for each, so you don't have to look them up. They cover:

* **Show and sequences**: show folder, create / open / close / save a sequence, sequence summary, rows, layers, timing tracks and marks, media files, render, batch render, check a sequence and import effects from another sequence.
* **Effects**: find, add, change, move and delete effects (many in one step), copy effects between rows, and a description of every effect's settings.
* **Music**: audio tracks, loudness and onsets, song structure, timing tracks built from the music, lyric breakdown.
* **Seeing the show**: pictures of a frame or of the layout, short clips (a contact sheet, MP4 or GIF), a video of the House Preview, and the color of every light of a model at a given moment.
* **Layout**: models, groups, 3D objects, submodels, faces, states, wiring, 3D placement and controllers.
* **Lights**: turn the output to your lights on or off.
* **Undo**: undo and redo, and undo of only the assistant's own changes to the sequence (it stops at anything you have changed since, so your work is never lost).
* **Advice**: how to plan and check a good sequence.

The server also offers three ready-made requests: **Sequence a song**, **Improve a section** and **Review a sequence**. Assistants that support MCP prompts can show them to you. **Review a sequence** only reports and changes nothing.

The full command list, with every parameter, is in [`documentation/xlDo Commands.txt`](https://github.com/xLightsSequencer/xLights/blob/master/documentation/xlDo%20Commands.txt) in the xLights source.

### Approving edits

Unless **API Edit Approval** is **Never**, an assistant has to ask before it edits the open sequence or the layout live. It sends a request, and xLights shows it to you:

![The Automation Edit Request window, with the Deny and Allow buttons](<../../../.gitbook/assets/automation-edit-request.png>)

The request says who is asking, which sequence, what it says it is going to do, and whether it is limited to some rows. If it also wants to change the layout, it says so. The buttons become active after half a second, so a double-click meant for something else can't answer it. A request that you don't answer goes away after 10 minutes, and nothing is allowed.

* **Allow** starts an *edit session*. The assistant can then make changes until the session ends.
* **Deny** refuses. The assistant can't change anything. A web page or another computer can't ask again for 10 minutes.

A session ends when you choose **Tools > End Automation Edit Sessions**, you press **Stop** above the sequencer, the sequence closes or is saved under a new name, the assistant ends it, or it has not been used for 30 minutes. A session limited to some rows can't change other rows, and can't use the normal undo or redo. A live edit sent without an approved session is refused.

While you are in the middle of an edit yourself, such as dragging an effect, or while a dialog is open in xLights, an assistant's change is turned away with a "busy" or "dialog is open" answer. The assistant can try again a moment later.

{% hint style="warning" %}
Only allow requests you started. A web page or another computer that uses the older script commands is shown in a different request, which says that it "wants to control xLights through its automation interface". If you allow that one, the caller can do anything a script can, including saving files, uploading to controllers and turning on output to lights, until you end it or it is unused for 30 minutes. It does not end when the sequence closes. With **Always**, programs on this computer are asked about in the same way.
{% endhint %}

### Watching and undoing an assistant's changes

While an assistant has a session, a strip above the sequencer shows it, with what it says it is doing:

![The strip above the sequencer, with the assistant's rows highlighted in its color](<../../../.gitbook/assets/automation-agent-bar.png>)

* **Stop** ends that assistant's sessions. Its changes stay, and can still be undone.
* **Undo last** takes back its newest change.
* **Undo all** takes back everything it changed. It stops at an effect that you have changed since.

When the assistant's session has ended, the strip shows **(finished)** after the text and **Close** in place of **Stop**. You can still use **Undo last** and **Undo all**. **Close** removes the assistant from the strip, and its changes stay.

Point at the text in the strip to see a list of the changes. Each change to the sequence is also a normal step in **Edit > Undo**, with the label the assistant gave it. The rows it is working on are highlighted in the grid. Changes to the layout are not in the strip: take those back with **Undo** on the Layout tab.

### Scripts and xlDo

The same commands are available over plain HTTP (REST) on the same port and through the `xlDo` command-line tool, so a script can do anything an assistant can. The rules above apply to them in the same way: over the network, a live edit needs an approved edit session, and **Auto** asks you before a web page or another computer changes anything.

On Windows, `xlDo.exe` is in the folder where xLights is installed. On a Mac and on Linux it is part of xLights: run the xLights program with `-xlDo` as its first option.

### On the iPad

The iPad app has the same automation interface, in **Settings > Automation**. Turn on the port first, and the other settings appear.

| Setting | Description |
| --- | --- |
| **Automation API** | **Off** (the default), **Port A (49913)** or **Port B (49914)** |
| **Access from** | **This iPad only** (the default) or **Other computers too**. Choose **Other computers too** to use an assistant on your computer. Anything on your network can then read the show and the sequence without asking. |
| **Edit approval** | **Auto (web pages and other computers)** (the default), **Always** or **Never**, as on a computer |
| **Connection** | Shows whether the port is open, and the address to give to the assistant, such as `http://192.168.1.30:49913/mcp`. While an assistant is allowed to edit, **End Automation Edit Sessions** is here too. |

It works only while xLights is on the screen. An assistant can edit, save and render the sequence that is open, change the layout, and turn the output to lights on and off. It can't open, create or close a sequence, so open the sequence first.

The request has the same **Deny** and **Allow** buttons. The strip above the sequencer says, for example, "Claude is editing", and its buttons are **Stop**, **Undo Last** and **Undo All**. Tap the number of steps to see a list of the changes.
