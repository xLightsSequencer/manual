# Services

The Services page (under Preferences) is where you enable and configure the third-party AI services that xLights can use. Once a service is enabled and configured, xLights can call it to generate color palettes, generate images (for example for the Pictures effect), turn the singing in a song into lyrics, and assist with automatically mapping imported sequences.

![The Services page of Preferences](<../../../../.gitbook/assets/prefs-services.png>)

{% tabs %}
{% tab title="Windows" %}

Open **File > Preferences...** and click **Services**. Click **OK** when you are done. If you close the window any other way, your changes are lost, even if you tested the service.

{% endtab %}

{% tab title="Mac" %}

Open **Preferences...** from the **xLights** menu and click **Services**. Changes are saved as you make them.

{% endtab %}

{% tab title="iPad" %}

Choose **Tools > AI Services…**. Each service has its own section with its settings, and shows if it is **Ready**, **Needs key** or **Disabled**. **Refresh model list** gets the list of models again, for the services that have one. The **Test** section is at the bottom. Changes are saved as you make them.

{% endtab %}

{% tab title="Linux" %}

Open **File > Preferences...** and click **Services**. Click **OK** when you are done. If you close the window any other way, your changes are lost, even if you tested the service.

{% endtab %}
{% endtabs %}

## Supported Services

xLights ships with a number of built-in AI service providers. All of them are listed on every system, except Apple Intelligence.

| Service | Notes | Can be used for |
| --- | --- | --- |
| **ChatGPT** | OpenAI's hosted models. Requires an API key, entered as **Bearer Token**. | Color Palette, Prompt, Images |
| **Claude** | Anthropic's hosted models. Requires an API key. | Prompt, Color Palette, Mapping |
| **Gemini** | Google's hosted models. Requires an API key. | Images |
| **Generic OpenAI Client** | Any local or remote service that implements the OpenAI v1 API. You supply a Base URL and an API key. | Prompt, Color Palette, Images, Speech to Text |
| **ollama** | Models that run on your own computer or network through Ollama. | Prompt, Color Palette |
| **Apple Intelligence** | On Apple Silicon Macs and on the iPad. | Color Palette (macOS 26 or iPadOS 26, or later), Images (macOS 15.4 or iPadOS 18.4, or later), Speech to Text |

Additional services can be supplied as plug-ins (placed in the `ai_plugins` folder next to the xLights executable) and will appear in the list automatically when present. The iPad does not use plug-ins.

{% hint style="warning" %}
ChatGPT, Claude and Gemini run on the servers of those companies. What you type, and other data that the feature needs, such as the names of your models, is sent to them. They may also charge you for use. The Generic OpenAI Client and ollama send this data to the address you enter. For speech to text, the Generic OpenAI Client also sends the audio.
{% endhint %}

## Configuring a Service

Each service is configured in the property grid at the top of the page. The settings available depend on the service, but generally include:

* Check boxes for each feature the service can be used for: **Enable Color Palette**, **Enable Images**, **Enable Mapping**, **Enable Prompt** and **Enable Speech to Text**. You can enable a service for just the features you want it to handle. A service with no box ticked is not used.
* An **API Key** (called **Bearer Token** for ChatGPT) for the services that require one.
* A **Model**, and for services that can also create images, an **Image Model**.

Some services have other settings:

* The Generic OpenAI Client has a **Base URL** for pointing at a local or remote endpoint, and a separate **Completion Model**, **Image Model** and **Transcribe Model**.
* ollama has a **Host**, a **Port** and an **Https** setting. The host is `localhost` unless you change it, which is right if Ollama runs on the same computer.

![The settings of ollama, with the Model list open](<../../../../.gitbook/assets/prefs-services-model-list.png>)

### Model Lists

For ChatGPT, the Generic OpenAI Client, and ollama, xLights can fetch the list of available models directly from the server and present it as a dropdown, so you can simply pick the model you want to use rather than typing its name. The list is refreshed when you change the service's credentials or endpoint. If xLights cannot get the list, type the name of the model. For Claude and Gemini you always type the name.

With ChatGPT and the Generic OpenAI Client you can also choose the image model in the **Generate Image** window.

## Testing a Service

At the bottom of the page, choose a service from the **Select Service** dropdown and click **Test** to confirm that xLights can reach it. The list has only the services that are enabled and configured. xLights reports whether the service responded successfully, or shows the error returned by the service.

![Select Service and the Test button](<../../../../.gitbook/assets/prefs-services-test.png>)

## What the Services Are Used For

Once enabled, the configured services are available from elsewhere in xLights:

* **Color palette generation** - generate a color palette from a text description. Choose **Generate Palette** in the menu of the Color panel.
* **Image generation** - generate an image from a text prompt with **Tools > Generate AI Image**, in the Pictures effect or in the Media Manager.
* **Sequence mapping** - assist with automatically mapping models when importing a sequence from another layout. The **AI Map** button in the import window uses a service with **Mapping** enabled first, and one with **Prompt** enabled for what is left. The button shows only if you have such a service.
* **Speech to text** - find the words of a song and put them on a timing track. Right-click a timing track and choose **AI Speech 2 Lyrics**, or choose **AI Lyrics from Audio** when you add a timing track.

{% hint style="info" %}
**iPad:** The names differ a little: **AI Generate Palette…** in the color palette menu, and **Tools > Generate AI Image…**. **AI Map** is in the import screen, and **AI Lyrics from Audio** is a choice when you add a timing track.
{% endhint %}

{% hint style="info" %}
The features that are actually available depend on the capabilities of the selected provider and your platform. For example, some Apple Intelligence features require a recent version of macOS, and not every provider can generate images.
{% endhint %}
