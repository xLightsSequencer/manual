# Run Scripts (Lua and Python)

### Overview

Scripts do repeated jobs for you: render and export a model from every sequence, import effects into many sequences, or upload to all your FPPs. A script works with the show folder that is open in xLights, so it can go through every sequence of your show.

Open **Tools > Run Scripts** to choose and run a script.

{% hint style="info" %}
Scripts are for people who are comfortable with a little programming, but you can also just run the ready-made ones. This page covers what xLights adds to the language. For Lua itself, see the [Lua 5.4 reference manual](https://www.lua.org/manual/5.4/).
{% endhint %}

| | Lua (.lua) | Python (.py) |
| --- | --- | --- |
| Windows | Yes | Yes |
| Mac | Yes | Yes |
| Linux | Yes | Depends on how your copy was built |
| iPad | No | No |

You do not have to install Lua or Python. If your copy of xLights runs Python scripts, the list in the window is called **Lua and Python scripts:**. Otherwise it is called **Lua scripts:**.

### Where scripts live

* Your own scripts go in a folder called `scripts` in your show folder. Every `.lua` and `.py` file in it is listed.
* xLights also comes with example scripts, and these are in the same list.
* **Download Scripts...** shows the scripts that are available online. Tick the ones you want and they are saved in your `scripts` folder.
* You can also read the examples [on GitHub](https://github.com/xLightsSequencer/xLights/tree/master/resources/scripts).

Some of the examples:

| Script | What it does |
| --- | --- |
| `BatchRenderSequence` | Renders and saves the sequences that you tick. There is a Lua and a Python version, which makes it a good one to learn from. |
| `BatchRenderExportModel` | Renders sequences and exports a video of one model from each. |
| `BatchCheckSequence` | Runs Check Sequence on many sequences. |
| `BatchPackageSequence` | Packages many sequences. |
| `BatchImportSequences` | Imports effects into many sequences. |
| `UploadFPPConnect` | Uploads the FPP Connect settings to an FPP that you choose. |

### Running a script

1. Back up your show folder before you run a script you do not know. A script can change or overwrite sequences and upload to your controllers.
2. Select **Tools > Run Scripts**.
3. Select a script. **Description:** shows what the author wrote about it. **View Script** opens the script itself.
4. Click **Run**, or double-click the script. Most scripts then ask what they should work on.
5. Watch **Output:**. It shows the messages of the script, and any error.

| Button | Description |
| --- | --- |
| **View Script** | Opens the selected script so that you can read or change it. |
| **Open Folder** | Opens the folder with the scripts. |
| **Refresh List** | Reads the folders again after you added a file. |
| **Download Scripts...** | Gets more scripts from the internet. |
| **Clear Output** | Empties the output. |

### What you can automate

A script can do much of what you can do by hand:

* **Sequences**: create, open, render, save, close, check and package them.
* **Effects**: add effects, and copy the effects of one model to another.
* **Import**: import the effects of another xLights sequence, an LOR S5 sequence or a SuperStar file.
* **Export**: export a model or the house preview as a video, or a model in another format.
* **Upload**: send settings to controllers, and settings and sequences to FPP.
* **Questions**: ask you to choose sequences, a model or a folder, or to type something.

### User interaction functions

These functions are part of xLights. In Lua you call them by name. In Python put `import xlights` at the top and write `xlights.` before the name.

| Function | Purpose |
| --- | --- |
| `Log(value)` | Writes a line to the output. In Python `print()` does this too. |
| `ShowMessage(text)` | Shows a message. |
| `PromptString(message)` | Asks for a text and returns it. |
| `PromptOption(question, title, button1, button2)` | Asks a question with two buttons and returns the label of the button that was clicked. |
| `PromptSelection(items, message)` | Lets the user choose one item from a list. |
| `PromptMultiSelection(items, message)` | Lets the user tick several items. All are ticked at first. |
| `PromptSequences()` | Shows the sequence list of Batch Render and returns the sequences that were ticked. It also returns whether **Force high definition** was on. |
| `PromptDirectory(message, defaultPath)` | Asks for a folder. |

Lua also has these helpers. Python has its own functions for the same jobs.

| Function | Purpose |
| --- | --- |
| `SplitString`, `JoinString` | Cut a text into a list, or join a list into a text. |
| `JSONToTable`, `TableToJSON` | Convert between JSON text and a Lua table. |

The show folder is in the variable `showfolder` in Lua, and in `xlights.ShowFolder` in Python.

### Common automation functions

Everything else goes through one function, `RunCommand`. You give it the name of a command and its settings, and it returns a table with the result. `res` is 200 when the command worked. If it failed, `msg` says why.

In Lua the settings are a table:

```lua
result = RunCommand('openSequence', { seq = 'Carol of the Bells.xsq', promptIssues = 'false' })
if result['res'] ~= 200 then
    Log(result['msg'])
end
```

In Python you can write them as named values:

```python
import xlights

result = xlights.RunCommand("openSequence", seq="Carol of the Bells.xsq", promptIssues=False)
print(result.get("msg", ""))
```

These are the commands you will use most:

| Command | What it does | Settings |
| --- | --- | --- |
| `getShowFolder` | Returns the show folder | None |
| `getModels` | Lists the models | `groups`: `false` leaves out the groups |
| `getControllers` | Lists the controllers | None |
| `openSequence` | Opens a sequence | `seq`, `promptIssues`, `force` |
| `newSequence` | Makes a new sequence | `mediaFile` or `durationSecs`, `frameMS`, `view`, `force` |
| `renderAll` | Renders the open sequence | `highdef` |
| `saveSequence` | Saves the open sequence | `seq` to save under another name |
| `closeSequence` | Closes the open sequence | `quiet`, `force` |
| `exportModel` | Exports one model | `model`, `filename`, `format` |

Without `force`, `openSequence` and `closeSequence` fail when the open sequence has unsaved changes, and `newSequence` fails when any sequence is open. With `force`, unsaved changes are lost. `quiet` makes `closeSequence` succeed when no sequence is open.

Commands with more settings are easiest to learn from the example scripts. The full lists are in `Lua Scripting.md` and `xlDo Commands.txt`, in the `documentation` folder of the xLights source on GitHub. The commands can grow with each release.

These are the formats for `exportModel`:

| Kind | Formats |
| --- | --- |
| Video | `mp4compressed`, `mp4highquality`, `mp4uncompressed`, `losslessrgb`, `prores4444`, `hdprores` |
| Moving picture | `gif` |
| Sequence data | `fseq`, `eseq`, `eseqcompressed`, `lsp`, `lorclipboard`, `lorclipboards5`, `vixenroutine`, `hls`, `minleon` |

### Example: batch export a model from every sequence

This Lua script asks for a model and some sequences, then saves an MP4 video of the model for each sequence. The videos go in the show folder.

```lua
-- Export an MP4 of one model from several sequences

models = RunCommand('getModels', { groups = 'false' })['models']
model = PromptSelection(models, 'Select Model')

for i, seq in ipairs(PromptSequences()) do
    Log('Working on ' .. seq)

    result = RunCommand('openSequence', { seq = seq, promptIssues = 'false' })
    if result['res'] == 200 then
        RunCommand('renderAll', { highdef = 'true' })

        -- the sequence name without its folder and ending
        name = string.gsub(seq, '.*[\\/]', '')
        name = string.gsub(name, '%.%w+$', '')

        result = RunCommand('exportModel', {
            model = model,
            filename = name .. '.mp4',
            format = 'mp4compressed'
        })
        Log(result['msg'])

        RunCommand('closeSequence', { quiet = 'true', force = 'true' })
    else
        Log(result['msg'])
    end
end

Log('Done')
```

This Python script renders and saves sequences:

```python
"""Render and save the selected sequences."""

import xlights

sequences, high_def = xlights.PromptSequences()

for seq in sequences:
    print("Working on", seq)
    xlights.RunCommand("openSequence", seq=seq, promptIssues=False, force=True)
    xlights.RunCommand("renderAll", highdef=high_def)
    result = xlights.RunCommand("saveSequence")
    print(result.get("msg", ""))
    xlights.RunCommand("closeSequence", quiet=True, force=True)
```

### Writing your own scripts

* Start from an example that works and change one thing at a time.
* Put a comment on the first line of the file that says what the script does. It is shown as the **Description:** in the window.
* Use `Log()` often. It shows how far the script got.
* Check `res` in the result of each command and log `msg` when it is not 200, so that you see why something failed.
* Try the script on one sequence, in a copy of your show folder, before you run it on all of them.
* Ask with `PromptOption` before a script overwrites sequences or uploads to controllers.
* For Python, the file `xlights.pyi` that comes with the example scripts lets a code editor suggest the functions and explain them.
