# Speakers

Sonorium plays its sound on the speakers in your home. A channel sends one stream of audio to one or more speakers; every speaker on that channel hears the same thing at the same time.

To turn on your first speaker and play to it, see [Getting Started](Getting-Started). This page covers the rest.

---

## Where speakers come from

- **Home Assistant:** in the Home Assistant app, every `media_player` in Home Assistant is listed, with its floor and area. In the Docker version, the same happens once Home Assistant is connected (**Settings → Connection**).
- **Your network (Docker):** Sonorium searches your network for Google Cast, Sonos, DLNA, AirPlay, LinkPlay and HEOS speakers by itself, and searches again from time to time.
- **Added by hand (Docker):** a speaker Sonorium doesn't find can be added by its address (see [How to add a speaker by its address](#how-to-add-a-speaker-by-its-address)).

A speaker found both in Home Assistant and on the network is listed once. You choose which way Sonorium plays to it with **Play via** (see [The speaker's ⋯ menu](#the-speakers--menu)).

Sonorium only uses the speakers you turn on. A speaker that is turned off never shows up when you build a channel.

---

## The Speakers page

Open it from **Settings → Speakers** in the menu on the left.

![The Speakers page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-page.png)

- **A: Search:** finds speakers by name.
- **B: All, Home Assistant, Discovered, Manual:** shows only the speakers from one source.
- **C: Hide offline:** hides speakers that can't be reached right now.
- **D: Rescan network:** searches the network for speakers again (Docker). The line next to it says when the last search ran and how many speakers it found.
- **E: Add speaker:** adds a speaker by its address (Docker).

Speakers are grouped by floor and area. Each group's header says how many of its speakers are turned on.

![One speaker's row](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-row.png)

- **F:** filled in when the speaker is online and can be reached.
- **G: Name:** click it to rename the speaker in Sonorium. The name in Home Assistant doesn't change.
- **H: Source:** How the speaker is connected to Sonorium. **HA** means Home Assistant, **Discovered** means Sonorium found it on your network, **Manual** means it was added by hand. There may be more than one entry for this. Finally, a badge shows how Sonorium talks to it, such as **Cast** (Google Cast), **Sonos**, **Linkplay**, or **Airplay**.
- **I: Address:** the speaker's network address, or its Home Assistant name.
- **J: Area:** This is generally populated when the speaker is discovered in HA. It can be changed in Sonorium; changing it here does not change the area inside of HA. Channels can pick speakers by area.
- **K: Offset:** plays this speaker louder or quieter than the channel's volume (from −20% to +20%), for a speaker that is naturally louder or softer than the others.
- **L: Test:** plays a short, quiet chime on the speaker, to check you have the right one.
- **M: Use:** turns the speaker on for Sonorium.
- **N: ⋯:** more options. A dot on it means the speaker's name or Play via was changed.

Every change on this page is saved straight away.

---

## The speaker's ⋯ menu

![The speaker's menu](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-menu.png)

**1:** Click **⋯** on the speaker's row.

- **2a: Rename:** the same as clicking the name.
- **2b: Reset name:** goes back to the speaker's own name. Shown greyed out when the name hasn't been changed.
- **3: Play via:** for a speaker found in more than one way, which way Sonorium plays to it: through Home Assistant, or straight to the speaker over your network. Playing straight to the speaker doesn't depend on Home Assistant.
- **Remove:** for a speaker added by hand, removes it.

---

## How to add a speaker by its address

In the Docker version, a speaker Sonorium doesn't find on its own (for example on another part of your network) can be added by its address. On the **Speakers** page, click **Add speaker** (**E** above).

![Add a speaker](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-add.png)

- **A: Address:** the speaker's IP address or network name.
- **B: Port:** leave it on **Auto** unless you know the speaker uses a different one.
- **C: Type:** **Detect automatically**, or the kind of speaker: Google Cast, Sonos, DLNA / UPnP, AirPlay, LinkPlay / Arylic or HEOS (Denon / Marantz).
- **D: Area:** the room the speaker is in.
- **E: Name:** leave it empty to use the speaker's own name.
- **F: Check connection:** tries to reach the speaker before adding it, and says whether it worked.
- **G: Add speaker:** adds it to the list.

---

## Speaker groups

A speaker group is a saved set of speakers, for example "Downstairs" or "Whole house". When you build a channel, you can pick the group instead of ticking each speaker.

### How to make a speaker group

![Steps 1 and 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/groups-1.png)

**1:** On the **Channels** page, click **Settings** in the menu on the left. The menu opens to show the settings pages.

**2:** Click **Speaker Groups**.

![Step 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/groups-2.png)

**3:** Click **Add group** in the top right. The **Add group** window opens.

![Steps 4, 5 and 6](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/groups-3.png)

**4:** Type a name for the group.

**5:** Tick the floors, areas or speakers to include. Ticking a floor or an area includes every speaker in it, including speakers added to it later.

**6:** Click **Add group**.

To use the group, pick it in the channel's **New Channel** or **Edit** window. The **Speaker group** choice appears there once you have at least one group.

---

## Changing a channel's speakers while it plays

Open the channel's **Edit** window (✎ on the channel), tick or untick speakers, and save. Speakers you add join the stream where it is, so they play in step with the others. Speakers you remove stop; the rest carry on without a break.

---

## Volume

Three things set how loud a speaker is:

1. **The channel's volume:** the slider on the channel. It applies to every speaker on the channel.
2. **The speaker's Offset** on the Speakers page: makes one speaker louder or quieter than the rest of its channel.
3. **The speaker's own volume:** set in Home Assistant or the speaker's own app.

For even volume across rooms, leave the channel at a moderate level, then use each speaker's Offset to even them out.

---

## Stream address (Home Assistant app)

Speakers fetch the sound from Sonorium over your network, at an address like `http://<your Home Assistant address>:8008/stream/channel1`. Many speakers (Google Cast, Sonos, Echo) can't look up `homeassistant.local`. If a speaker doesn't play:

1. In Home Assistant, go to **Settings → Add-ons → Sonorium → Configuration**.
2. Set `sonorium__stream_url` to your Home Assistant's IP address with port 8008, for example `http://192.168.1.100:8008`.
3. Save, and restart Sonorium.

Give Home Assistant a fixed IP address (a DHCP reservation in your router), so the address doesn't change.

---

## Supported speakers

**Home Assistant app:** any `media_player` in Home Assistant that can play an internet audio stream: Google Cast (Chromecast, Google Home, Nest), Sonos, Amazon Echo, Music Assistant players, VLC and most smart speakers with a Home Assistant integration.

**Docker:** Google Cast, Sonos, DLNA / UPnP, AirPlay, LinkPlay / Arylic and HEOS speakers on your network, plus Home Assistant's speakers when Home Assistant is connected.

**Windows app:** this computer's own speakers, DLNA / UPnP, Sonos and Arylic / LinkPlay. See [Standalone App](Standalone-App).

Direct Bluetooth speakers aren't supported: Sonorium streams over the network.

---

## Troubleshooting

### A speaker is listed as offline
- Check the speaker is switched on and connected to your network.
- In the Home Assistant app, check Home Assistant can see it: **Developer Tools → States**, find its `media_player`.
- In the Docker version, click **Rescan network** on the Speakers page.

### A speaker doesn't play
1. **Test it:** click **Test** on its row on the Speakers page. If you hear the chime, the speaker is reachable.
2. **Check the stream address** (Home Assistant app): it must use an IP address, not `homeassistant.local` (see [Stream address](#stream-address-home-assistant-app)).
3. **Check the network:** the speaker must be able to reach the computer Sonorium runs on. Speakers on a separate network (a guest Wi-Fi, or another VLAN) often can't.
4. **Try Play via:** for a speaker found in more than one way, switch **Play via** in its ⋯ menu.

### Sound cuts out
- Wi-Fi congestion or a weak signal at the speaker.
- Too many channels at once for the computer running Sonorium: check its CPU and memory.

### Speakers on the same channel are slightly out of step
A small delay between speakers is normal over Wi-Fi. A large one usually means a congested network; wired speakers stay closer in step.

### The same sound plays twice on one speaker
- The speaker may be on two channels at once: check each channel's speakers.
- Another automation or app may be playing to it as well.
