# Sequences and Playlists

New in 1.6.1. A channel can now change over time:

- A **sequence** walks through a theme's presets, gliding from one to the next. For example, a mild summer storm that becomes a heavy one.
- A **playlist** plays themes one after another on a channel.

---

## Sequences

![Edit sequence](https://raw.githubusercontent.com/synssins/sonorium/main/screenshots/Sequence_Editor.png)

A theme can have sequences: some of its presets in the order you choose. Each preset plays for a random time in a range, then the channel glides into the next one. At the end a sequence plays the list backwards, starts again or stops.

- **Sequence:** plays presets of this theme in the order you choose, gliding from one to the next. Marked with the sequence icon (square, triangle, circle).
- **Sequences menu:** lists this theme's sequences. Pick one to edit it, or Add sequence to make one.
- **Time on each preset:** each preset plays for a random time in this range (minutes), drawn fresh each time.
- **Ramp:** how long the glide to the next preset takes (seconds).
- **At the end:** Reverse plays the list backwards, Start again goes back to the first preset, Stop stays on the last one.
- **Theme defaults:** empty fields use the theme's time and ramp, set at the bottom of the Sequences menu.
- **Order:** drag a preset, or use its ⋯ menu.
- **Save:** saves the sequence at once. Every channel playing this theme can pick it.
- **Picking one:** preset lists show the sequences after the presets. Picking a preset by hand stops a running sequence.
- **Edit:** pick a sequence in the preset field below, then Edit.

### How to make a sequence

**Before you start:** a sequence plays presets you've already saved, so the theme needs at least two presets. If it doesn't have them yet, see [Presets](Presets). This example uses the theme "A Rainy Day... Or is it?" and its presets "Were those sprinkles?", "Mild Summer Storm" and "Heavy Summer Storm", to make a storm that builds.

![Step 1](images/make-sequence-1.png)

**1:** Start on the **Channels** page, the page Sonorium opens on. Click **Themes** in the menu on the left.

The Themes page lists every theme as a card. Each card shows the theme's icon, name, how many tracks it has, and its categories.

![Step 2](images/make-sequence-2.png)

**2:** On the card of the theme you want, click **Edit**. The Theme Editor opens over the page.

![Steps 3 and 4](images/make-sequence-3.png)

**3:** Click **Sequences**, above the list of tracks. A menu opens. Its top part lists the theme's sequences, if it has any (the number on the button is how many). Its bottom part, **Theme defaults**, holds the times a new sequence starts with.

**4:** In the menu, click **Add sequence…**. The **Add sequence** window opens.

![Steps 5, 6 and 7](images/make-sequence-4.png)

The window has three parts:
- At the top: the sequence's **Name**, **Time on each preset** (each preset plays for a random number of minutes between the two values), **Ramp** (how many seconds the glide from one preset to the next takes), and **At the end** (what happens after the last preset: play the list backwards, start again from the first, or stop on the last).
- In the middle: **Presets**, the list of presets the sequence plays, in order. It starts empty.
- At the bottom: a summary of the sequence, and the **Save** and **Cancel** buttons. Until the list holds at least two presets, the summary reads "Add at least 2 presets" and there is nothing to save.

**5:** Click the **Name** box and type a name for the sequence, for example "Storm rolls in".

**6:** Click **Add preset**. A menu lists the theme's presets. The ★ marks the theme's default preset.

**7:** Click the preset that should play first. It is added to the list.

Repeat steps 6 and 7 for each preset, in the order they should play. You can also change **Time on each preset**, **Ramp** and **At the end** now, or leave the values from the theme's defaults.

![Step 8](images/make-sequence-5.png)

As presets are added, the bar above the list shows the order they play in, with an arrow between each. With **At the end** set to **Reverse**, a **reverse** mark at the end shows that the sequence plays the list backwards after the last preset. The summary at the bottom now reads, for example, "3 presets · 5–15 min each · 30 s ramp".

To change the order, drag a preset by the handle on its left, or use the ⋯ button on its right.

**8:** Click **Save**. The sequence is saved straight away; you don't need to click **Save theme** afterwards. It now appears in the **Preset** menu of every channel playing this theme, after the presets, marked with the sequence icon (a square, a triangle and a circle).

### Play a sequence

A theme's sequences are listed in the **Preset** menu on the channel card, after its presets, marked with the sequence icon. Pick one and the channel plays its presets in turn. The **Now** line under the fields shows the preset playing and when it changes; **Next** skips to the next step.

Picking a preset by hand stops the sequence. In Home Assistant, sequences are options of the channel's Preset select, as "*name* (sequence)" (see [MQTT Entities](MQTT-Entities#preset-select)).

### In a sequence step: While playing

![A sequence step: While playing](https://raw.githubusercontent.com/synssins/sonorium/main/screenshots/Step_While_Playing.png)

In a sequence, a preset's **⋯ › Advanced…** has a **While playing** tab: the same controls as the Theme Editor, for that step only.

- **While playing:** changes how tracks play while this step plays, for this sequence only. The same controls as the Theme Editor. A value you change shows in green; anything you don't change follows the preset.
- **Revert changes:** puts back the settings as they were when Save was last pressed: for one track or group in its ⋯ menu, or for everything at the top of the list. A value set back to the preset's follows the preset again.
- **Coming in / Leaving:** how tracks change as the step starts and ends (see Advanced transitions).
- **Rise:** in an Ebb & Flow track's ⋯ menu: how fast it rises. Gradual rises as smoothly as it falls. Sudden jumps up quickly and eases back down, like gusts of wind or waves on rocks. *Duration* sets how long each rise and fall takes. A group can set the same Rise for every file.

### Advanced transitions

The same dialog sets, track by track, how each track comes in and how it leaves, in any combination, with a pre-fade of up to 90 s before the step.

- **Advanced:** in a sequence, a preset's ⋯ › Advanced sets how each track comes in, and how it leaves.
- **Coming in / Leaving:** tracks this step turns on or makes louder, and tracks the next step turns off or makes quieter.
- **Smooth:** no button on. The track follows the sequence's ramp.
- **Buttons:** click to turn a style on, click again to turn it off. Each style that's on shows its own setting under Setting.
- **Pre-fade:** starts the change this many seconds before the step.
- **Gusts / Gusts dying down:** rises or falls in uneven surges. Intensity sets how rough. Max volume caps the peaks at the preset volume.
- **Swell / Smooth fade:** one curved fade. Speed sets how much of the fade time (pre-fade plus ramp) it uses.
- **Build / Thin out:** Intermittent tracks play more often and louder over the fade, or less often and quieter. Amount sets how much.
- **Distance / Recede:** starts faint and muffled, like far-off thunder, and ends clear at the preset volume; or drifts away. How far sets the distance.
- **Start fresh / Finish then stop:** plays from the start of the file with a short fade, for music, voices and rhythm; or lets the current play finish, then stops.
- **Preview:** ▶ plays that track's change on this device and follows your edits.
- **File fades:** a file's own Fade in and Fade out (Theme Editor, the track's ⋯ menu) apply on top of every style.
- **Combining styles:** several styles can be on together. They all work over the same fade time (pre-fade plus ramp). For example:
  - **Gusts + Distance:** wind starts far off and muffled, and surges unevenly as it comes closer.
  - **Gusts + Swell:** the surges ride on one curved rise instead of a steady one.
  - **Gusts + Start fresh:** the file plays from its start and rises in uneven surges.
  - **Build + Distance:** thunder comes more often and louder as it moves from far off to close.
  - **Thin out + Recede:** thunder comes less often and quieter as it drifts away.
  - **Smooth fade + Finish then stop:** fades out over the fade time; if the current play ends first, it stops there with a short fade.

Sequences and their While playing changes are saved in the theme, so an exported theme plays the same elsewhere.

---

## Playlists

![Playlists](https://raw.githubusercontent.com/synssins/sonorium/main/screenshots/Playlists.png)

The **Playlists** page holds themes that play one after another: each entry is a theme, with a preset or sequence if you want one, played in order or shuffled, for a random time in the playlist's range, once or on repeat.

- **Entry:** a theme, plus a preset or sequence of that theme if you want one. Without one, the theme plays its default settings.
- **Play each:** every entry plays for a random time in this range (minutes), drawn fresh each time. Then the next entry starts.
- **In order, Shuffle:** Shuffle mixes the order on every pass.
- **Repeat:** starts over after the last entry. Without it the channel stops after the last entry.
- **Green dot:** a channel is playing the playlist now.
- **Sequence entry:** plays the whole sequence once, then the playlist moves on.
- **Fit sequences into the playlist time:** a sequence entry plays for the playlist's time like any other entry, with its steps shortened or lengthened to fit.
- **Reorder:** drag an entry, or use its ⋯ menu.

### Make a playlist

1. Open **Playlists** in the menu and click **Add playlist**.
2. Give it a name and add entries with **Add entry**: a theme, and a preset or sequence if you want one.
3. Set **Play each**, the order and Repeat, then save.

### Play a playlist

On a channel's card, press the **playlist** button right of the fields and pick the playlist. The fields then show **Playlist** and **Playing** (the entry playing now). The **Now** line shows when the next entry starts, and **Next** skips to it. Press the palette button to go back to a single theme.

Each new entry crossfades to its theme. A channel's playlist and its place in it are saved, so a stopped channel carries on with the entry it was on.

In Home Assistant, each channel has a **Playlist** select, a **Next** button and a **Step** sensor (see [MQTT Entities](MQTT-Entities#playlist-select)).

### Theme cycling became playlists

Older versions had theme cycling on each channel. The first time 1.6.1 starts, a channel's theme cycling is turned into a playlist, once.

---

## See also

- [Track Settings](Track-Settings) - modes, sections and groups
- [Presets](Presets) - the steps of a sequence
- [API Reference](API-Reference#sequences-and-playlists) - sequences and playlists over the REST API
- [docs/PLAYBACK.md](https://github.com/synssins/sonorium/blob/main/docs/PLAYBACK.md) - the full detail
