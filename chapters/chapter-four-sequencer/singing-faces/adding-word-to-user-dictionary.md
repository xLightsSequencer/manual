# Adding Word to User Dictionary

xLights uses dictionaries to break down the words of your lyrics into phonemes (the sounds of a word). Names, slang and made-up words may be missing. A word that is missing gets no phonemes, so the face keeps its mouth still. You can add such words to your own dictionary.

## Adding a word

Select **Tools > User Lyric Dictionary**. The **Lyric Dictionary** window opens.

![Lyric Dictionary window with a new word and words added before](<../../../.gitbook/assets/sequencer-lyric-dictionary.png>)

1. Type the new word in **Word**.
2. In **Sounds like**, type one or more words that xLights knows and that together sound like the new word, with a space between them. In the picture, 'zoo black' is used for the made-up word 'zorblax'. The sounds appear after **Phonemes**.
3. Click **Add**. The word appears under **Your words**.
4. If you know the phonemes, you can type them yourself. Double-click the phonemes of the word under **Your words** and change them. You can leave **Sounds like** empty in that case.
5. Click **Save**. If **Save** is grayed out, the phonemes of a word are missing or wrong.

{% hint style="info" %}
**iPad:** Open your show folder, then go to **Tools > User Lyric Dictionary…** and tap **+**. Enter the word and its phonemes, with a space between the phonemes, and tap **Done**. Then tap **Save**. The iPad has no **Sounds like** box, so you need to know the phonemes.
{% endhint %}

The new word works right away. Go back to the timing track, right-click the word and select **Breakdown Word** (on the iPad, touch and hold it and select **Breakdown This Word**). The image shows the result after adding the word 'zorblax'.

![Phonemes below a word that was added to the dictionary](<../../../.gitbook/assets/sequencer-user-word-phonemes.png>)

If xLights already knows the word, it asks whether to use your own phonemes instead. This is how you change the way a word is broken down.

To change a word later, double-click its phonemes under **Your words**. To remove words, select them and click **Delete**. On the iPad, tap a word to change it, or swipe to delete it. Click **Save** when you are done.

{% hint style="info" %}
Phonemes are written with a space between them. For example, 'sleigh' is S L EY1. The number after a vowel tells how strongly it is spoken.
{% endhint %}

## User Dictionary File Location

Your words are saved in a file with the name user_dictionary in your show folder. It is part of your show, so it is there on every computer that uses this show folder.

The other dictionaries, standard_dictionary and extended_dictionary, come with xLights. Don't change them, because they are replaced each time you install a new version. If you have a dictionary file with one of these names in your show folder, xLights uses that one instead of its own.

To look at them:

* **Windows:** They are in the dictionaries folder, in the folder where xLights is installed. This is normally C:\Program Files\xLights.
* **Mac and iPad:** They are inside the xLights app.
* **Linux:** They are in the share/xLights/dictionaries folder, in the folder where xLights is installed. This is normally /usr.

## Editing the User Dictionary

{% hint style="warning" %}
This is an advanced method. It is recommended to use the **Lyric Dictionary** window instead.
{% endhint %}

If you have a long list of words, you can edit the file itself. The user_dictionary file is a simple text file without an extension. Open it with a text editor, such as Notepad on Windows or TextEdit on a Mac, and save it as plain text. If your show folder doesn't have the file yet, add one word in the **Lyric Dictionary** window first.

Each line has one word, followed by its phonemes. Put spaces between them, not tabs. Lines that start with ## are comments. If you save in the **Lyric Dictionary** window later, xLights writes the file again without your comments.

```
WOWZA  W AW1 Z AH0
SLEIGH  S L EY1
```

A word with a hyphen, such as 'screa-um', can be added as it is. If xLights doesn't find the whole word, it looks up the parts, 'screa' and 'um'.

## Dictionaries for other languages

xLights comes with English dictionaries only. To break down lyrics in another language, you need two text files for that language, without an extension and saved as UTF-8:

| File                                   | What is in it                                                                                    | Example of a line               |
| -------------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------- |
| The language, then \_dictionary        | The words of the language, each with its sounds                                                  | BONJOUR  FR_B FR_ON FR_J FR_OU FR_R |
| The language, then \_phoneme\_mapping | The sounds of the language, each with its mouth shape: AI, E, etc, FV, L, MBP, O, U or WQ | FR_B MBP                        |

For French, for example, the files are french_dictionary and french_phoneme_mapping. Put both in your show folder, in a media folder, or in a folder named dictionaries inside one of these.

The right-click menus of the timing track then let you select the language for **Breakdown Words** and **Breakdown Word**. **Automatic** finds the language of each phrase by itself. Your own user_dictionary is used first in every language.

{% hint style="info" %}
**iPad:** You can't select a language on the iPad. It always breaks down words in English. Your own words in user_dictionary do work.
{% endhint %}
