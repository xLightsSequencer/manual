# Label Model

### Label Model

The Label Model is a simple text model that displays a line of text directly in the layout and preview. It is not meant to control lights - instead it is used to annotate the layout, add signage, mark areas of a display, or otherwise place readable text alongside your other models. The text is drawn centered on the model and scales with the model's size in the layout.

{% hint style="info" %}
A label still takes up one channel and has a **Start Channel** like any other model. You don't have to connect it to anything.
{% endhint %}

To add one, click the **Label** button above the preview on the Layout tab, then drag in the preview. **Esc** cancels. Make the model taller to make the text larger.

{% hint style="info" %}
**iPad:** labels are shown and their settings can be changed in **Tools > Edit Layout...**, but **Label** is not in the list of models you can add. Add the label on a computer first.
{% endhint %}

![A Label model with the text Garage in the Layout preview](<../../../.gitbook/assets/layout-label-preview.png>)

The following properties are available for the Label Model:

| **Options/Setting** | **Description** |
| --- | --- |
| **Label Text** | The text that is displayed by the model. Defaults to "Label". |
| **Font Size** | The font size used to draw the text (8 to 40, default 14). In the layout the size of the text comes from the size of the model, so a larger font only makes large text sharper. |
| **Text Color** | The color used to draw the text. Defaults to white. |

![Label settings with the text Garage, Font Size 14 and Text Color white](<../../../.gitbook/assets/layout-label-settings.png>)

The rows below these are the same for every model. See [Model Settings](model-attribute/README.md). **Strand/Node Names**, **Faces**, **Dimming Curves**, **States**, **SubModels**, **Pixel Size**, **Pixel Style** and **Black Transparency** are gray because they make no sense for a label.
