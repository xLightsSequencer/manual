# Command Line

You can start xLights from a command line or a script. For example, you can render all your sequences with one script, or open xLights with the lights already on.

{% hint style="info" %}
**iPad:** There is no command line on the iPad. Use [Batch Render](../chapter-seven-ipad/controllers-and-playback.md#batch-render) to render many sequences at once.
{% endhint %}

## Start xLights

These are the places where the installers normally put xLights. Use your own path if yours is somewhere else.

{% tabs %}
{% tab title="Windows" %}

In Command Prompt:

```
"C:\Program Files\xLights\xLights.exe" --help
```

In PowerShell, put `&` in front:

```
& "C:\Program Files\xLights\xLights.exe" --help
```

The version from the Microsoft Store is not in this folder. For scripts, use the version with the installer.
{% endtab %}

{% tab title="Mac" %}

In Terminal:

```
/Applications/xLights.app/Contents/MacOS/xLights --help
```

xLights can only use folders that you have opened in it before. Open the show folder, and the folder for the output, in xLights once before you use them on the command line.
{% endtab %}

{% tab title="Linux" %}

With the AppImage, in a terminal in the folder where you saved it:

```
./xLights-20xx.xx-x86_64.AppImage --help
```

The AppImage can also start the companion programs. Use `-xschedule`, `-xcapture`, `-xfade`, `-xscanner` or `-xsmsdaemon`.
{% endtab %}
{% endtabs %}

The examples below only say `xLights`. Use the full path from above.

## Render Without a Window

`--headless` renders sequences to .fseq files, shows no window, and stops when it is done. It is the best choice for scripts.

```
xLights --headless -s "/path/to/show" "/path/to/show/Song.xsq"
```

Render everything in the show folder, and put the results somewhere else:

```
xLights --headless -s "/path/to/show" --outputdir "/path/to/output" "/path/to/show/*.xsq"
```

* You must give the show folder with `-s` and at least one sequence.
* You can name several sequences, or use `*` and `?`. Put quotes around the pattern.
* Without `--outputdir`, the files go to the FSEQ folder that is set for the show.
* For each sequence, xLights prints the name of the .fseq file and how many seconds it took.
* If a render fails, xLights prints a message. In most cases the old .fseq file then stays as it was.
* Media folders that you set in xLights are not used. If your pictures and videos are outside the show folder, give their folder with `-m`.

When it ends, the exit code tells a script how it went:

| Exit code | Meaning |
| --- | --- |
| 0 | Everything was rendered. |
| 1 | At least one sequence was not rendered or its file could not be written. |
| 2 | The show folder could not be loaded. |
| Another number | The command has a mistake. For example, the show folder or the sequence is missing. |

In Command Prompt on Windows, put `start /wait ""` in front of the command. Command Prompt then waits until xLights is done, and `%ERRORLEVEL%` has the exit code.

## Render or Check with the Normal Window

`-r` opens xLights, renders the sequences you name, and closes. It does the same as [Batch Render](../chapter-five-menus/tools/README.md#batch-render) in the Tools menu.

```
xLights -r -s "/path/to/show" "/path/to/show/*.xsq"
```

`-cs` opens xLights, runs Check Sequence on the sequences you name, and closes. The report of each sequence opens in your web browser.

```
xLights -cs -s "/path/to/show" "/path/to/show/Song.xsq"
```

With both, the exit code is 1 if a sequence could not be opened, rendered or checked.

## Open a Sequence

```
xLights "/path/to/show/Song.xsq"
```

Without `-s`, xLights looks for the show folder. It starts in the folder of the sequence and goes up until it finds one.

If you open a packaged sequence (.xsqz or .zip), you can look at it but not save it. If you name both a package and sequences, only the package is opened.

## All Options

You can use the short or the long form.

| Short | Long | What it does |
| --- | --- | --- |
| `-h` | `--help` | Shows the list of options. |
| `-s` | `--show` | The show folder to use. |
| `-m` | `--media` | The media folder to use. Without it, xLights looks for media in the folder you give with `-s`. |
| `-hl` | `--headless` | Renders to .fseq without a window. |
| `-r` | `--render` | Opens xLights, renders, and closes. |
| `-od` | `--outputdir` | Where the .fseq files go, with `-hl` or `-r`. |
| `-cs` | `--checksequence` | Opens xLights, runs Check Sequence, and closes. |
| `-o` | `--on` | Turns on **Output to Lights** at the start. xLights does not warn you if another xLights or xSchedule is already sending. |
| `-q` | `--quiet` | Writes messages about the command line to the log, so that no window waits for a click. |
| `-w` | `--wipe` | Resets all xLights settings on this computer. Your show folder is not touched. |
| `-a` | `--aport` | Turns on the xFade A port. |
| `-b` | `--bport` | Turns on the xFade B port. If you use both, A is used. |
| `-fc` | `--fseqcmp` | Compares two .fseq files. The exit code is 0 if they are the same, 1 if they differ and 2 if one could not be read. With `-s` it also lists the differences for each model. |
| `-fh` | `--fseqhash` | Prints a check code for the contents of each .fseq file. Two files with the same code play the same. With `-s` you get a code for each model. |

{% hint style="warning" %}
`-w` also makes xLights forget your show folder and preferences. Write them down first.
{% endhint %}

## A Script That Renders the Whole Show

{% tabs %}
{% tab title="Windows" %}

Save this as a `.bat` file and start it with Task Scheduler:

```
"C:\Program Files\xLights\xLights.exe" --headless -s "D:\Shows\Christmas" "D:\Shows\Christmas\*.xsq"
```
{% endtab %}

{% tab title="Mac" %}

Save this as a shell script and start it when you want:

```
#!/bin/sh
/Applications/xLights.app/Contents/MacOS/xLights --headless -s "$HOME/Shows/Christmas" "$HOME/Shows/Christmas/*.xsq"
```
{% endtab %}

{% tab title="Linux" %}

Save this as a shell script and start it when you want, while you are logged in to the desktop:

```
#!/bin/sh
"$HOME/Apps/xLights.AppImage" --headless -s "$HOME/Shows/Christmas" "$HOME/Shows/Christmas/*.xsq"
```
{% endtab %}
{% endtabs %}

Close xLights before the script runs, so that it does not render a sequence that you are still changing.
