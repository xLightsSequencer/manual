# Live Collaboration

With live collaboration, several people edit the same sequence at the same time. Everyone sees the others' changes as they are made. One person is the **host**. The host has the show and saves the work. The others join from their own computer or iPad.

You can mix Windows, Mac, Linux and iPad in one session.

| How you connect | Who can use it | Where the people are |
| --- | --- | --- |
| Local network | Windows, Mac, Linux, iPad | On the same network |
| SharePlay | Mac, iPad | Anywhere, in a FaceTime call or a Messages conversation |

{% hint style="info" %}
Live collaboration is a beta. Make a [backup](../chapter-five-menus/file/backup-and-recovery.md) of your show before you use it. If you only want to use the same show folder as someone else, and not the same sequence at the same time, see [Sharing a Show Folder](sharing-a-show-folder.md).
{% endhint %}

## Before You Start

* Everyone needs the same version of xLights.
* Everyone must turn the feature on first. It is off until you do.
* On a Mac or iPad, allow **Local Network** when the system asks.

{% tabs %}
{% tab title="Windows" %}

Open **File > Preferences...**, click **Other** and turn on **Live collaboration (beta)**. The File menu now has a **Collaborate** submenu.

Older versions of Windows cannot look for sessions on the network. You can still join a host on Windows or Linux by address.
{% endtab %}

{% tab title="Mac" %}

Open **Preferences...** from the **xLights** menu, click **Other** and turn on **Live collaboration (beta)**. The File menu now has a **Collaborate** submenu.
{% endtab %}

{% tab title="iPad" %}

Open **Settings**, tap **Collaboration** and turn on **Live collaboration (beta)**. Enter **Your name in sessions**.

The sequencer toolbar now has a **Collaborate** button with two people on it, and the sequence list has **Join Session**.
{% endtab %}

{% tab title="Linux" %}

Open **File > Preferences...**, click **Other** and turn on **Live collaboration (beta)**. The File menu now has a **Collaborate** submenu.

Finding sessions needs the Avahi service (`avahi-daemon`). Without it you can still join a host on Windows or Linux by address.
{% endtab %}
{% endtabs %}

## Host a Session

{% tabs %}
{% tab title="Windows" %}

1. Open the sequence and save it.
2. Choose **File > Collaborate > Host Session...**.
3. Enter your name as the others will see it.
4. Give the 6-digit **Pairing code** in the **Live Collaboration** window to the people who join.
{% endtab %}

{% tab title="Mac" %}

1. Open the sequence and save it.
2. Choose **File > Collaborate > Host Session...**.
3. Enter your name as the others will see it.
4. Give the 6-digit **Pairing code** in the **Live Collaboration** window to the people who join.

To use SharePlay, choose **Host via SharePlay - Start in FaceTime Call** when you are in a call, or **Host via SharePlay - Invite with Messages...** when you are not. No code is needed.
{% endtab %}

{% tab title="iPad" %}

1. Open the sequence and save it.
2. Tap the **Collaborate** button and check your name.
3. Tap **Start Session**.
4. Give the 6-digit **Pairing Code** to the people who join.

To use SharePlay, use **Start in FaceTime call** or **Invite with Messages…** under **Host via SharePlay**. No code is needed.
{% endtab %}

{% tab title="Linux" %}

1. Open the sequence and save it.
2. Choose **File > Collaborate > Host Session...**.
3. Enter your name as the others will see it.
4. Give the 6-digit **Pairing code** in the **Live Collaboration** window to the people who join.
{% endtab %}
{% endtabs %}

![The Collaborate submenu of the File menu](<../../.gitbook/assets/collaborate-menu.png>)

![The Live Collaboration window of the host with the pairing code and two other people](<../../.gitbook/assets/collaborate-session-window.png>)

The **Live Collaboration** window shows who is in the session, on which kind of device, with which role, and which rows are assigned to them. **Close** only hides the window. Open it again with **File > Collaborate > Session Window...**, or click the session button in the status bar.

### Editors and Viewers

Everyone who joins is an editor and can change things. To let someone only watch, select the name and click **Make Viewer**. **Make Editor** changes it back. Tick **New people join as viewers** if you want to decide for each person.

## Join a Session

{% tabs %}
{% tab title="Windows" %}

1. Choose **File > Collaborate > Join Session...**.
2. Select the session. If it is not in the list and the host uses Windows or Linux, type the address from the host's **Live Collaboration** window in **Or join by address**.
3. Type the **Pairing code** that the host gives you.
4. Click **Join** and enter your name.
{% endtab %}

{% tab title="Mac" %}

1. Choose **File > Collaborate > Join Session...**.
2. Select the session. A SharePlay session in your call is in the same list and needs no code.
3. Type the **Pairing code** that the host gives you.
4. Click **Join** and enter your name.
{% endtab %}

{% tab title="iPad" %}

1. On the sequence list, tap **Join Session**.
2. Choose the session. A SharePlay session in your call is in the same list and needs no code.
3. Type the **6-digit code** that the host gives you.
4. Tap the **Join** button with the name of the sequence.
{% endtab %}

{% tab title="Linux" %}

1. Choose **File > Collaborate > Join Session...**.
2. Select the session. If it is not in the list and the host uses Windows or Linux, type the address from the host's **Live Collaboration** window in **Or join by address**.
3. Type the **Pairing code** that the host gives you.
4. Click **Join** and enter your name.
{% endtab %}
{% endtabs %}

![The Join Collaboration Session window with two sessions in the list, the first one selected](<../../.gitbook/assets/collaborate-join.png>)

![The Join Session screen on the iPad](<../../.gitbook/assets/ipad-join-session.png>)

On a computer, xLights closes the sequence you have open first. It asks what to do with changes you have not saved. On the iPad, close the open sequence yourself before you join.

### If You Do Not Have the Same Show

Tick **Fetch show files that differ from the host's**. On the iPad it is called **Fetch show files that differ**. xLights then copies the host's layout, audio and media where they differ from yours, into a separate folder. Your own show folder is never changed. On the iPad this is already on.

Without it:

* You still work with the host's layout, in a separate copy, if yours is different.
* If your audio file is missing or different, you cannot join.
* If pictures or videos are missing or different, those effects are blank or look different for you.

## Work Together

* Edits show up for everyone as you make them.
* Undo only takes back your own edits, not those of others.
* If two people change the same thing, a notice tells you. Sometimes it has **Put on New Layer**, which keeps your version on a layer of its own.
* You can edit the layout and the controllers too. While someone has a part of a model open in an editor, such as its submodels, the others cannot change that part.
* The sequence settings cannot be changed during a session.

### Divide the Rows

Right-click the heading of a row to agree who works on it.

* The host chooses a person under **Assign to**.
* Others can choose **Assign to Me**.
* **Release** makes the row free again.

### What Only the Host Can Do

* Send output to the lights
* Upload to controllers
* Save the sequence of the session, the layout and the controllers
* Save perspectives

## Save and End

The host saves in the usual way, as often as needed.

* **Host**: choose **File > Collaborate > End Session**. xLights asks to save if there are changes. On the iPad, choose **Save and End** or **End Without Saving**. The session ends for everyone.
* **Others**: choose **File > Collaborate > Leave Session**. On the iPad, tap **Leave Session**.

After you leave, you can keep working on your own copy. The host does not get what you change then. To keep the copy:

* If you worked in your own show folder, choose **File > Save As**. On the iPad, tap **Save a Copy…**.
* If you worked on a copy of the host's show, click **Save a Copy...** in the **Live Collaboration** window and choose an empty folder. xLights puts the show and the sequence there, and you can open that folder as a show folder.

If the host drops out of the network, the session goes on. Someone else in the session takes over.

## If It Does Not Work

| Problem | What to do |
| --- | --- |
| There is no **Collaborate** menu or button | Turn on **Live collaboration (beta)**. See [Before You Start](#before-you-start). |
| The session is not in the list | Check that both devices are on the same network, and not on a guest network. If both devices are Windows or Linux computers, you can use **Or join by address**. |
| You cannot join because of the version | Install the same version of xLights on both devices. |
| You cannot join because of the audio | Tick **Fetch show files that differ from the host's**. |
| **Host via SharePlay (not available)** | SharePlay needs FaceTime on a Mac or an iPad. Use **Host Session...** instead. |
