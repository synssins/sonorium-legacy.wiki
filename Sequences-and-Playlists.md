# Sequences and Playlists

New in 1.7.0. A channel can now change over time:

- A **sequence** walks through a theme's presets, gliding from one to the next. For example, a mild summer storm that becomes a heavy one.
- A **playlist** plays themes one after another on a channel.

---

## Sequences

![Edit sequence](https://raw.githubusercontent.com/synssins/sonorium/main/screenshots/Sequence_Editor.png)

A theme can have sequences: some of its presets in the order you choose. Each preset plays for a random time in a range, then the channel glides into the next one. At the end a sequence plays the list backwards, starts again or stops.

These are the same words as the **?** help in the Theme Editor:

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

### Make a sequence

1. Make the presets first (see [Presets](Presets)), for example "Light rain", "Rain" and "Heavy storm".
2. In the Theme Editor, open **Sequences** above the track list and pick **Add sequence…**.
3. Add the presets in the order you want, and set the time on each preset, the ramp and what happens at the end.
4. Click **Save**.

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

Older versions had theme cycling on each channel. The first time 1.7.0 starts, a channel's theme cycling is turned into a playlist, once.

---

## See also

- [Track Settings](Track-Settings) - modes, sections and groups
- [Presets](Presets) - the steps of a sequence
- [API Reference](API-Reference#sequences-and-playlists) - sequences and playlists over the REST API
- [docs/PLAYBACK.md](https://github.com/synssins/sonorium/blob/main/docs/PLAYBACK.md) - the full detail
