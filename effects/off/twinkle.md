# Twinkle

![Twinkle effect icon](<../../.gitbook/assets/effect-twinkle-icon.png>)

![Sequencer Grid](<../../.gitbook/assets/effect-twinkle-grid.png>)

![Twinkle effect settings](<../../.gitbook/assets/effect-twinkle-settings.png>)

The Twinkle effect fades single lights up and down, each at its own moment. It is similar to the [Shimmer](shimmer.md) effect, but more random. One or multiple colors can be used for the effect.

| Option/Settings | Description |
| --- | --- |
| **Percent of Lights** | How many of the lights of the model twinkle (2 to 100, default 3). Has a value curve. |
| **Twinkle Steps** | How many frames one twinkle takes, from dark to bright and back (2 to 400, default 30). A higher number gives slower and smoother twinkles. Has a value curve. |
| **Style** | **New Render Method** is the default for new effects. After each twinkle, a light in a new random place takes over, and it can start at any brightness. **New Render Method (Fade In)** does the same, but the new light starts dark and fades in. **Old Render Method** keeps the look of sequences made with older versions of xLights. |
| **Strobe** | Each light flashes for a moment once in every twinkle instead of fading. |
| **Re-Randomize after twinkle** | Only for **Old Render Method**, where each light stays in its place. The box is gray with the other styles. On: a light gets a new random color and a new random moment after each twinkle. |
