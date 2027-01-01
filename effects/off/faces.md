# Faces

![Icon](<../../.gitbook/assets/image (144).png>)

![Sequencer Grid](<../../.gitbook/assets/image (1041).png>)

![Settings of the Faces effect](<../../.gitbook/assets/effect-faces-settings.png>)

The Faces effect makes a face sing or talk. It lights the mouth shape that goes with each sound of the lyrics, together with the eyes and the outline of the face.

The model needs a face definition, and the lyrics need a timing track with phonemes. [Singing Faces](../../chapters/chapter-four-sequencer/singing-faces/README.md) explains how to make both. On a model without a face definition, the effect lights nothing. When you import a Papagayo file, you only get the timing track, so you still add the Faces effect yourself.

| **Option/Settings** | Description |
| ------------------- | ----------- |
| **Phoneme** | Shows one fixed mouth position (default **AI**). **(off)** shows no mouth. |
| **Timing Track** | Takes the mouth positions from a lyric timing track. The list only has timing tracks that are broken down into phrases, words and phonemes. |
| **Face Definition** | Sets the face definition to use. They are set up on the **Layout** tab, with the **Faces** property of the model. Matrix faces stored in the sequence are in the list too. |
| **Eyes: State** | **Open**, **Closed**, **Auto** (default) or **(off)**. **Auto** blinks now and then, but only while the mouth is at rest. **(off)** shows no eyes, but a matrix face then uses its pictures with closed eyes. |
| **Eyes: Blink Frequency** | How often the eyes blink with **Auto**: **Slowest**, **Slow**, **Normal** (default), **Fast** or **Fastest**. |
| **Eyes: Blink Duration** | How long the eyes stay closed in a blink: **Short** (50 ms), **Normal** (100 ms, default), **Long** (200 ms) or **Longer** (400 ms). |
| **Show outline** | Shows the outline of the face, if the face definition has one (default off). |
| **Suppress shimmer** | Ignores "-shimmer" after a phoneme in the timing track, so the mouth doesn't flicker (default off). |
| **Use State as outline** | Colors the outline with a state of the model. Only with **Show outline**. The state must be of the type **Node Ranges** with **Force Custom Colors** ticked. |
| **Suppress when not singing** | Hides the face where the timing track has no lyrics (default off). Only with a **Timing Track**. |
| **Lead In/Out Frames** | Number of frames the face appears before the lyrics start and stays after they end (0 to 1000, default 0). Only with **Suppress when not singing**. |
| **Fade during lead in/out** | Fades the face in and out during the lead in/out frames. Only with **Suppress when not singing**. |
| **Transparent Black** | Makes the black pixels of a matrix face transparent, so the layers below show through. A higher number (0 to 300, default 0) also makes dark pixels transparent. |

The rest of the settings only work with a matrix face, which uses pictures. They are the same as in the [Pictures](pictures.md) effect.

| **Option/Settings** | Description |
| ------------------- | ----------- |
| **Movement** | How the face moves: **none**, **left**, **right**, **up**, **down**, the four diagonals, the **peekaboo** directions, **wiggle**, **zoom in**, **flag wave**, **up once**, **down once**, **vector** and the **tile** directions. The default is **none**. |
| **Movement Speed** | How fast it moves (0 to 20.0, default 1.0). |
| **Frame Rate Adj** | Speeds up or slows down an animated GIF (0 to 20.0, default 1.0). |
| **Offsets In Pixels** | The positions are in pixels instead of a percentage of the model (default off). |
| **Scaling** | How the picture fits the model. **Default (from face)** uses the image placement of the face definition. |
| **Start Position** tab | **X-axis Center** and **Y-axis Center** move the face (-100 to 100, default 0). Both have a value curve, except with the **vector** movement. **Wrap X** makes the part that leaves on one side come back on the other. |
| **End Position** tab | Where the face ends with the **vector** movement. |
| **Start Scale** tab | Size of the face at the start, in percent (0 to 1000, default 100). |
| **End Scale** tab | Size of the face at the end, in percent (0 to 1000, default 100). |

{% hint style="info" %}
On a model group only matrix faces work. The group uses the face definition of its first model.
{% endhint %}

### Color Palette

The color palette is used to determine the color of the singing face. If **Force Custom Colors** is ticked in the model's face definition, the custom colors take precedence and the palette will not change the effect's colors.

![Color palette with the first six colors numbered 1 to 6](<../../.gitbook/assets/effect-faces-palette-colors.png>)

![Singing bulb with the mouth, eyes and outlines numbered in palette order](<../../.gitbook/assets/image (390).png>)

| Palette Color | Face Nodes |
| ------------- | ---------- |
| 1st Palette Color | Mouth Nodes |
| 2nd Palette Color | Eyes Open/Closed Nodes |
| 3rd Palette Color | Outline Nodes |
| 4th Palette Color | Outline2 Nodes |
| 5th Palette Color | Eyes Open2/Closed2 Nodes |
| 6th Palette Color | Eyes Open3/Closed3 Nodes |

If **Phoneme** is **(off)**, there is no mouth and every other part moves up one color: the eyes use the 1st color, the outline the 2nd, and so on.

If you choose **Rendered** as the face definition, xLights draws a simple face itself. This only works on a model that has a matrix face: without any face definition nothing lights up, and **Rendered** is not in the list if the model has a face definition made of nodes. It uses the 1st color for the mouth, the 2nd for the outline and the 3rd for the eyes.

{% content-ref url="../../chapters/chapter-four-sequencer/singing-faces/" %}
[singing-faces](../../chapters/chapter-four-sequencer/singing-faces/)
{% endcontent-ref %}
