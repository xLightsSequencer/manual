# Effect Symbols

An effect symbol is one effect that you use in many places. All effects that are linked to a symbol share the same settings and colors. When you change one of them, they all change.

Use a symbol when the same effect comes back again and again in a sequence, such as the look of a chorus on ten different props. If you decide later that it should be blue, you change it once.

Effect symbols need xLights 2026.13 or later. They work on the desktop and on the iPad.

| What you use                       | What happens when you change it later                                                                                             |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Copy and paste                     | Each copy is separate. You have to change them one by one.                                                                        |
| [Effect preset](effect-presets.md) | Effects you placed with the preset don't change. A preset can hold many effects, and works in all sequences of your show.         |
| Effect symbol                      | All linked effects change together. A symbol holds the settings of one effect, and is saved in the sequence where you created it. |

## Creating a symbol

1. Right-click the effect on the grid and select **Create Symbol from Effect...**.
2. Enter a name for the symbol and click **OK**. Each symbol needs its own name.

![Right-click menu of an effect with the symbol commands](<../../.gitbook/assets/effect-symbol-create-menu.png>)

{% hint style="info" %}
**iPad:** Touch and hold the effect and select **Create Symbol from Effect…**. Enter a name and tap **Create**.
{% endhint %}

The effect you used is now linked to the symbol. Linked effects have a small light blue triangle in their bottom right corner.

## Using a symbol in more places

There are two ways to add linked effects:

* Copy a linked effect and paste it somewhere else in the same sequence. The new effect is linked too.
* Select one or more effects that are already on the grid, right-click and select **Link to Symbol**, then the symbol. On the iPad, touch and hold one effect, select **Link to Symbol…** and tap the symbol.

{% hint style="warning" %}
When you link an effect, it takes over the effect type, settings and colors of the symbol. Its own settings are replaced. It keeps its place and length.
{% endhint %}

## Changing a symbol

Select any of the linked effects and change its settings or colors as usual. The symbol and all other linked effects change with it.

These things stay separate for each effect:

* its start and end time
* its description
* whether it is locked
* whether its rendering is turned off

## Unlinking an effect

If one of the effects needs to look different, unlink it first. Right-click it (touch and hold it on the iPad) and select **Unlink from Symbol**. The effect keeps the settings it has now, and is an ordinary effect again.

## Effect Symbol Library

The library lists all symbols in the sequence. Select **Edit > Effect Symbol Library...**.

![Effect Symbol Library with two symbols and the number of linked effects](<../../.gitbook/assets/effect-symbol-library.png>)

| Column             | What it shows                              |
| ------------------ | ------------------------------------------ |
| **Symbol Name**    | The name of the symbol                     |
| **Effect Type**    | The type of effect, such as Bars          |
| **Linked Effects** | How many effects are linked to the symbol  |

* To rename a symbol, select it and click **Rename...**, or double-click it. The linked effects stay linked.
* To delete a symbol, select it and click **Delete**. The linked effects stay on the grid with the settings they have now, and become ordinary effects.

{% hint style="info" %}
**iPad:** The library is in **Tools > Effect Symbols…**. Swipe a symbol to rename or delete it.
{% endhint %}

## Converting symbols to ordinary effects

Versions of xLights before 2026.13 don't know effect symbols. Before you give a sequence to someone with an older version, select **Edit > Convert All Symbols to Effects**. On the iPad, this is in **Tools > Effect Symbols…**. All effects keep their settings, and the symbols are removed.

When you package a sequence that has symbols, xLights asks whether to convert them in the package. Your own sequence does not change.
