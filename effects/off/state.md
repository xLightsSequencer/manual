# State

![Icon](<../../.gitbook/assets/image (200).png>)

![Sequencer Grid](<../../.gitbook/assets/image (1143).png>)

![State effect settings](<../../.gitbook/assets/effect-state-settings.png>)

The State effect turns named groups of lights on a model on and off. It is similar to the [Faces](faces.md) effect, but works for props that are not standard faces, such as a reindeer Coro face or a seven segment FM 'Tune to' sign with a colon and a dot. For example:

![Lit star and reindeer props with eyes and mouths](<../../.gitbook/assets/effect-state-prop-faces.png>)

![Two seven segment digits made with LED modules](<../../.gitbook/assets/effect-state-prop-digits.png>)

![Tall seven segment tune-to sign being built](<../../.gitbook/assets/effect-state-prop-tune-to-sign.png>)

You define the states once, on the model. Each state has a name and a list of nodes. One definition can have up to 200 states. On the sequencer, the State effect then turns on one state, or follows the labels of a timing track.

There are modes to show numbers and to count down, and color options to cycle through colors or give each state its own color.

| Option/Settings | Description |
| --- | --- |
| **State Definition** | Which of the state definitions of the model to use. |
| **State** | Shows one state for the whole effect. Choose the state from the list, or **\<ALL>** for all of them. |
| **Timing Track** | Shows the states that are named in the labels of a timing track. |
| **Mode** | What to do with the label of a timing mark: **Default**, **Iterate**, **Countdown**, **Time Countdown** or **Number**. See [Modes](state.md#modes). It is only used with a timing track. |
| **Color** | **Graduate** (the default), **Cycle** or **Allocate**. See [Colors](state.md#colors). |
| **Fade(ms)** | Fades the states in at the start and out at the end of each timing mark (0 to 1000 milliseconds, default 0). It is only used with a timing track. |

The effect also works on a submodel. Then only the nodes that are in the submodel light up.

{% hint style="info" %}
**iPad:** Use the effect with a **Timing Track**. The **State** list on the iPad shows the names of the definitions instead of the states, so you cannot choose a single state there. Choose it on a computer. The iPad then shows it with "(missing)" behind the name, but it works.

Make the state definitions on a computer too if you can. The iPad can edit them, but only as a plain list, see [Define states on the iPad](state.md#define-states-on-the-ipad).
{% endhint %}

## Definition

On the **Layout** tab, create a new [Custom Model](../../chapters/chapter-four-tabs/models/custom-model.md), named 'Bruno' (the reindeer) for this example. States also work on other types of models. Select the model and find the **States** row in its settings.

![Settings of the model Bruno with the States row and its button boxed](<../../.gitbook/assets/effect-state-model-properties.png>)

In a second example in this section, a custom model named 'TuneTo' has been created for the numbers of the 'Tune to' sign.

Click the **States** row and then its **...** button. The **Model Definitions** window opens on the **States** tab, with a preview of the model on the right.

![States tab with the states wink, blink, eyesleft and eyesright](<../../.gitbook/assets/effect-state-definition.png>)

1. Click **Add** and type a name for the definition ('State1' in this example).
2. Choose **Node Ranges** or **Single Nodes** in the drop-down box. With **Node Ranges**, a state can have many nodes. With **Single Nodes**, you choose one node per row. Choose this first, because changing it later empties the definition without asking.
3. In each row, type the name of a state in the **State** column and its nodes in the **Nodes** column. A row needs both. xLights shows the missing part in red. Do not use spaces, commas, semicolons or colons in the name of a state.
4. Click **OK**.

In the example, 'wink' turns on nodes 1, 5 and 8, and 'blink' turns on nodes 1, 2, 5 and 8. You can use any words. Just make sure that the same words are used on the timing track.

There are other ways to choose the nodes of a row with **Node Ranges**:

* Drag a box around the nodes in the preview.
* Double-click the **Nodes** cell to open a window where you pick the nodes.

For a different set of states on the same model, click **Add** again and make a new definition (say 'State2'). **More...** has commands to copy, rename and import definitions, to export them to other models, and to shift or reverse the nodes.

By default the colors come from the palette of the effect. Tick **Force custom colors** to give the states fixed colors instead. This adds a **Color** column. Double-click a cell in that column to pick the color. A state without a color is white.

To check your work with **Node Ranges**:

* **Select state** shows one state in the preview. **Play** steps through all of them, and **Speed (ms)** sets how fast.
* **Model display** shows the lights in **All Colors** or **White Only**.
* **Output to lights** lights the real prop.

With **Node Ranges**, right-click a row to insert, move, sort, clear or delete rows, or to import a submodel or a state definition. With **Force custom colors**, you can also select several rows and change their colors at once.

### Numbers

For a sign with digits, first create or import the custom model with **Model Data**, in the same way as other custom models. These are the grids of a 'Tune to' sign and of a sign with two digits.

![Custom model grid of a tune-to sign](<../../.gitbook/assets/effect-state-tuneto-model-data.png>)

![Custom model grid of a sign with two seven segment digits](<../../.gitbook/assets/effect-state-digits-model-data.png>)

Then add a state definition and click **7 Segment Display**. Tick the digits that your sign has, and xLights fills in the names of the states:

| States | Digit |
| --- | --- |
| 0 to 9 | The ones, the digit on the right |
| 00 to 90 | The tens |
| 000 to 900 | The hundreds |
| 0000 to 9000 | The thousands |
| colon | The colon of a clock |
| dot | The decimal point |

Now type the nodes that light up for each state. In this example each number is a state with its own nodes.

![State definition named tuneto with the states 0 to 90](<../../.gitbook/assets/effect-state-seven-segment-definition.png>)

### Define states on the iPad

Open **Tools > Edit Layout…**, tap the model and open **States** in the **Model Data** section. You can add a definition, add its values by name, tap the hand to pick nodes, and save. The values have the names that xLights uses in its files: `s001-Name` is the name of the first state, `s001` its nodes and `s001-Color` its color. A new definition also needs the key `Type` with the value `NodeRange`, or no lights turn on. The iPad has no **7 Segment Display** and no **Play**.

## Use It in a Sequence

On the **Sequencer** tab, drop the State effect on the model ('Bruno' in this example).

1. Add a [timing track](../../chapters/chapter-four-sequencer/timing-tracks.md), or select one ('New Timing' in this example). Make two timing marks. For example, press **t** while the sequence plays.
2. Hold **Shift** and double-click the space between the two marks. Type the names of the states, for example `eyesleft, eyesright, wink`. (Without **Shift**, a double-click plays that part, unless you changed [Double Click Mode](../../chapters/chapter-five-menus/file/settings/effects-grid.md#double-click-mode).)
3. Select the State effect. In **Effect Settings**, select 'State1' as **State Definition**, select **Timing Track** and choose 'New Timing'.
4. Select **Iterate** as **Mode**.

![Timing track with a label, the State effect below it and its settings](<../../.gitbook/assets/effect-state-timing-track.png>)

The states 'eyesleft', 'eyesright' and 'wink' now light up one after the other. Each gets an equal part of the time between the marks.

The names in a label can be separated by a space, a comma, a semicolon or a colon. Upper and lower case do not matter. A `*` or `<ALL>` turns on all the states.

You can create several timing tracks with labels, for example one for each prop.

To turn on one state without a timing track, select **State** and choose the state from the list.

## Modes

| Mode | What it does with the label |
| --- | --- |
| **Default** | Turns on all the states in the label together, for as long as the mark lasts. |
| **Iterate** | Turns on the states in the label one after the other. Each gets an equal part of the time. |
| **Countdown** | Counts down in seconds from the number in the label, starting at the timing mark. |
| **Time Countdown** | Counts down from a time, starting at the beginning of the effect. Type minutes and seconds with a colon, such as `1:30`. It shows only minutes and seconds, so start below one hour. |
| **Number** | Shows a number with one decimal, such as the frequency of an FM station. For `101.5` it uses the state 'dot' and moves the digits one place to the left, so that the 5 is in the ones. |

![Timing track with the labels 123 and 456](<../../.gitbook/assets/effect-state-number-labels.png>)

With the labels above, **Countdown** counts down from 123, and then from 456 at the next mark. Make the marks long enough for the countdown.

In **Default** mode, you name the digits yourself. To turn on the number 123, the label is `100,20,3`.

The countdown and number modes only work with the state names in the table under [Numbers](state.md#numbers).

## Colors

* **Graduate** starts with the first color of the palette and blends through the others until the end of the effect.
* **Cycle** changes to the next color at each timing mark.
* **Allocate** gives each state its own color ('eyesleft', 'eyesright', 'wink'). The first state in the definition gets the first color, and so on. When there are more states than colors, the colors repeat.

If **Force custom colors** is ticked in the state definition, those colors are used and this setting does nothing.
