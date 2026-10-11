# Getting Started with Sonorium

Sonorium plays ambient sound, such as rain, wind, a forest or a busy tavern, on the speakers in your home. Instead of one recording on repeat, it mixes several recordings together and keeps changing how they play, so the sound doesn't loop noticeably.

## Installation

This section covers the Home Assistant add-on. For Docker, see [Docker](https://github.com/synssins/sonorium#docker) in the README; for the Windows app, see [Standalone App](Standalone-App).

### One-Click Install (Recommended)

Click the button below to add the Sonorium repository to your Home Assistant:

[![Add Repository](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsynssins%2Fsonorium)

Sonorium needs the **Mosquitto broker** add-on (Settings → Add-ons → Add-on Store), started with **Start on boot** on.

Then:
1. Go to **Settings** → **Add-ons** → **Add-on Store**
2. Find "Sonorium" and click **Install**
3. Click **Start**
4. Click **Open Web UI** (or find Sonorium in your sidebar)

### Manual Installation

1. In Home Assistant, go to **Settings** → **Add-ons** → **Add-on Store**
2. Click the three dots (⋮) in the top right → **Repositories**
3. Add: `https://github.com/synssins/sonorium`
4. Click **Add** → **Close**
5. Refresh the page, find "Sonorium", and click **Install**

## Before you start

This guide takes you from a fresh install to sound playing on a speaker. It has four parts:

1. [Enabling speakers](#enabling-speakers): tell Sonorium which speakers it may use.
2. [Creating a channel](#creating-a-channel): a channel is one stream of sound, played on one or more speakers.
3. [Assigning speakers to the channel](#assigning-speakers-to-the-channel): choose where the channel plays.
4. [Loading a theme](#loading-a-theme): choose what the channel plays, and start it.

Sonorium opens on the **Channels** page, so every part starts there. The theme used in this guide, **A Rainy Day... Or is it?**, comes with Sonorium.

---

## Enabling speakers

Sonorium finds the speakers in your home (from Home Assistant, and on your network in the Docker version), but it only uses the ones you turn on. A speaker that is turned off never shows up when you build a channel, so this is the first thing to set up.

![Open Settings, then Speakers](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/getting-started-speakers-1.png)

**1:** On the **Channels** page, click **Settings** in the menu on the left. The menu opens to show the settings pages.

**2:** Click **Speakers**.

![Find the speaker and turn it on](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/getting-started-speakers-2.png)

The **Speakers** page lists every speaker Sonorium knows about, grouped by floor and area (for example "Ground Level · Office"). Each row shows:

- **The dot** on the left: filled in when the speaker is online and can be reached.
- **Name:** the speaker's name. Click it to rename the speaker in Sonorium.
- **Source:** How the speaker is connected to Sonorium. **HA** means Home Assistant, **Discovered** means Sonorium found it on your network, **Manual** means it was added by hand. There may be more than one entry for this. Finally, a badge shows how Sonorium talks to it, such as **Cast** (Google Cast), **Sonos**, **Linkplay**, or **Airplay**.
- **Address:** the speaker's network address or Home Assistant name.
- **Area:** This is generally populated when the speaker is discovered in HA. It can be changed in Sonorium; changing it here does not change the area inside of HA. Channels can pick speakers by area.
- **Offset:** makes this speaker louder or quieter than the channel's volume, for a speaker that plays louder or softer than the rest.
- **Test:** plays a short, quiet chime on the speaker, so you can check you have the right one.
- **Use:** the switch that turns the speaker on for Sonorium.

**3:** Click the **Search speakers** box and type part of the speaker's name. This guide uses a speaker called **Office_C97A**, so "Office" finds it. You can also narrow the list with **All**, **Home Assistant**, **Discovered** and **Manual**, or hide speakers that are offline.

**4:** Click the **Use** switch on the speaker's row to turn it on.

![The speaker is turned on](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/getting-started-speakers-3.png)

The switch is now on, and the count at the top of the area (here "3 of 4 on") goes up by one. The speaker is saved straight away; there is no Save button on this page.

If a speaker you expect isn't listed, click **Rescan network** to search again, or **Add speaker** to add it by its address.

---

## Creating a channel

A channel is one stream of sound. It plays one theme (or one playlist) on the speakers you give it. You can have several channels at once, for example one for the office and one for the living room, each playing something different.

![Click New Channel](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/getting-started-channel-1.png)

**1:** On the **Channels** page, click **New Channel** in the top right. The **New Channel** window opens.

![Name the channel](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/getting-started-channel-2.png)

The window has two halves. On the left: the channel's name, what it plays, and its volume. On the right: the speakers it plays on.

**2:** Click the **Channel name** box and type a name, for example "Office". If you leave it empty, Sonorium names it "Channel" followed by a number, for example "Channel 1".

Under **Plays**, **Theme** is already selected. Leave it there for this guide. (**Playlist** plays several themes one after another; see [Sequences and Playlists](Sequences-and-Playlists).)

Keep the window open for the next part.

---

## Assigning speakers to the channel

The right half of the **New Channel** window lists the speakers you turned on in [Enabling speakers](#enabling-speakers), grouped by floor and area.

![Find and tick the speaker](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/getting-started-assign-1.png)

**3:** Click the **Search speakers** box and type part of the speaker's name, for example "Office".

**4:** Tick the box next to the speaker.

The speaker now shows as a tag under the search box, and the bottom of the list reads "1 speaker selected". To play on more than one speaker, tick more boxes. Ticking a floor or an area selects every speaker in it. To remove a speaker, untick it, or click the **×** on its tag.

Keep the window open for the next part.

---

## Loading a theme

A theme is the sound itself: a set of recordings Sonorium mixes together, such as rain, wind and thunder.

![Pick the theme](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/getting-started-theme-1.png)

**5:** In the list of themes on the left, click **A Rainy Day... Or is it?**. The theme's name appears above the list, and a **Theme preset** box appears below it.

![Choose no preset, or the default preset](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/getting-started-theme-2.png)

A preset is a saved version of the theme's mix: for example, the same storm with the thunder turned off, or with the rain louder. A theme can have several presets.

**6:** Click the **Theme preset** box. A list of the theme's presets opens.

**7:** Choose how the theme plays:
- **7a: Default settings** plays the theme as it is, with no preset.
- **7b:** the preset marked with a **★** is the theme's default preset. Sonorium picks it for you when you choose the theme, so you only need to change this if you want something else.

Presets marked with the sequence icon (a square, a triangle and a circle), such as **Storm builds**, are sequences: they play several presets one after another. See [Sequences and Playlists](Sequences-and-Playlists).

![Create the channel](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/getting-started-theme-3.png)

**8:** Click **Create Channel**. The window closes and the new channel appears on the **Channels** page.

![Play the channel](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/getting-started-theme-4.png)

**9:** Click **Play**. Sonorium starts the theme on the channel's speakers. It fades in over a few seconds rather than starting at full volume.

To stop, click the same button again; it now reads **Stop**.

You can change the theme or preset at any time from the boxes on the channel, while it plays. The slider under them is the speakers' volume.

---

## Next steps

- [Themes](Themes): make your own themes and upload sound files.
- [Track Settings](Track-Settings): control how each sound in a theme plays.
- [Presets](Presets): save different versions of a theme's mix.
- [Sequences and Playlists](Sequences-and-Playlists): let a channel change over time.
