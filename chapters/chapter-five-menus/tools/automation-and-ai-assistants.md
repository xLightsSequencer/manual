# Automation and AI Assistants

## Automation and AI Assistants

Other programs can control xLights while it is running: your own scripts, the `xlDo` command-line tool, and AI assistants such as Claude Code that speak the Model Context Protocol (MCP). An assistant can read your layout and sequences, look at rendered frames, and edit the open sequence live. Each change shows on screen as it is made and is one step in **Edit → Undo**. Nothing changes until you allow it.

All of this goes through the **automation port**, which is off until you turn it on.

{% hint style="info" %}
The MCP server is in xLights 2026.17 and later. Edit approval, edit sessions and the agent bar described below are in 2026.22 and later.
{% endhint %}

### Turning on the automation port

Open **File → Preferences → Output**.

![Preferences, Output page](<../../../.gitbook/assets/preferences-output.png>)

* **API Port**: *Disabled* turns automation off. *Port A (49913)* or *Port B (49914)* turns it on. Two copies of xLights running at the same time need different ports. The same setting chooses which copy xFade and xSchedule's Jukebox talk to.
* **API Access From**: *This computer only* (the default) listens on 127.0.0.1, so only programs on this computer can connect. *Other computers too* listens on every network interface.
* **API Edit Approval**: who has to be approved by you before they can change anything.
  * **Auto** (the default): web pages and other computers need your approval for everything that changes anything. Programs on this computer need it only for live editing of the open sequence and layout (see [Approving edits](#approving-edits)).
  * **Always**: every caller outside xLights needs your approval.
  * **Never**: nobody is asked. This also trusts any web page open in your browser, and, with *Other computers too*, every computer on your network. **Auto is recommended.**

Lua and Python scripts run from **Tools → Run Scripts** never need approval. See [Lua Scripting](lua-scripting.md).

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

`claude mcp list` should then show `xlights: http://127.0.0.1:49913/mcp (HTTP) - ✔ Connected`.

**Other MCP clients**: add the same address as an HTTP MCP server in the client's settings.

#### What an assistant can do

The server lists its tools to the assistant, with a description and parameters for each, so you don't have to look them up. They cover:

* **Show and sequences**: show folder, open / close / save a sequence, sequence summary, rows, layers, timing tracks and marks, render.
* **Effects**: find, add, change, move and delete effects (many in one step), copy effects between rows, and a description of every effect's settings.
* **Music**: audio tracks, loudness and onsets, song structure, timing tracks built from the music, lyric breakdown.
* **Seeing the show**: pictures of a frame or of the layout, short clips (a contact sheet, MP4 or GIF), and the colour of every light of a model at a given moment.
* **Layout**: models, groups, view objects, submodels, faces, states, wiring and 3D placement.
* **Undo**: undo and redo, and undo of only the assistant's own changes (it stops at anything you have changed since, so your work is never lost).

The full command list, with every parameter, is in [`documentation/xlDo Commands.txt`](https://github.com/xLightsSequencer/xLights/blob/master/documentation/xlDo%20Commands.txt) in the xLights source.

### Approving edits

Unless **API Edit Approval** is *Never*, an assistant has to ask before it changes the open sequence or the layout. It sends a request, and xLights shows it to you:

![Automation Edit Request](<../../../.gitbook/assets/automation-edit-request.png>)

The request says who is asking, which sequence, what it says it is going to do, and whether it is limited to some rows. The buttons become active after a moment, so a double-click meant for something else can't answer it.

* **Allow** starts an *edit session*. The assistant can then make changes until the session ends.
* **Deny** refuses. The assistant can't change anything.

A session ends when you choose **Tools → End Automation Edit Sessions**, the sequence closes, the assistant ends it, or it has not been used for 30 minutes. A session limited to some rows can't change other rows and can't use undo or redo. An edit sent without an approved session is refused.

While you are in the middle of an edit yourself, such as dragging an effect, an assistant's change is turned away with a "busy" answer, and the assistant tries again a moment later.

{% hint style="warning" %}
Only allow requests you started. With **Auto**, a web page or another computer asking to use the automation interface at all is shown a different request: if you allow it, that caller can do anything a script can, including saving files, uploading to controllers and turning on output to lights, until you end it or it is unused for 30 minutes.
{% endhint %}

### Watching and undoing an assistant's changes

While an assistant has a session, a strip above the sequencer shows it, with what it says it is doing:

![Agent bar above the sequencer](<../../../.gitbook/assets/automation-agent-bar.png>)

* **Stop** ends that assistant's sessions. Its changes stay, and can still be undone.
* **Undo last** takes back its newest change.
* **Undo all** takes back everything it changed.

Each change is also a normal step in **Edit → Undo**, with the label the assistant gave it. The rows it is working on are highlighted in the grid. Newer builds show **Close** in place of Stop once an assistant has finished.

### Scripts and xlDo

The same commands are available over plain HTTP (REST) on the same port and through the `xlDo` command-line tool, so a script can do anything an assistant can. The rules above apply to them in the same way: over the network, a live edit needs an approved edit session, and **Auto** asks you before a web page or another computer changes anything.

### On the iPad

The iPad app has the same automation interface, in **Settings → Automation**: **Automation API** (*Off*, *Port A (49913)* or *Port B (49914)*), **Access from** (*This iPad only* or *Other computers too*) and **Edit approval**. The MCP address is `http://<the iPad's address>:49913/mcp`, and **End Automation Edit Sessions** is in the same section.
