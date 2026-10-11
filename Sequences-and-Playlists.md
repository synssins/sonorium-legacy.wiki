# Sequences and Playlists

Sequences and playlists let a channel change over time on its own, without anyone touching it.

- A **sequence** stays on one theme and moves through some of its presets, gliding from one to the next. The scene changes, but it's still the same place: light rain becomes a storm, and the storm passes.
- A **playlist** moves through several themes: an hour in the tavern, then a forest, then rain.

---

## Sequences

### What a sequence is

A preset is a saved version of a theme's mix (see [Presets](Presets)). A sequence is a list of a theme's presets in the order you choose. The channel plays the first preset for a while, then glides into the second, and so on.

For example, the theme "A Rainy Day... Or is it?" has the presets "Were those sprinkles?", "Mild Summer Storm" and "Heavy Summer Storm". A sequence with those three, in that order, is a storm that builds.

A sequence has four settings:

- **Time on each preset:** each preset plays for a random number of minutes between the two values, picked fresh each time. A range instead of a fixed time keeps the changes from feeling scheduled.
- **Ramp:** how many seconds the change from one preset to the next takes. During the ramp every track moves gradually to its level in the next preset, like several people slowly turning their own volume knobs at once. A long ramp is a change you barely notice; a short one is a storm that arrives quickly.
- **At the end:** what happens after the last preset. **Reverse** plays the list backwards (the storm builds, then dies down again), **Start again** goes back to the first preset, and **Stop** stays on the last preset.
- **Theme defaults:** if Time on each preset or Ramp is left empty, the sequence uses the theme's defaults, set at the bottom of the **Sequences** menu in the Theme Editor.

A sequence belongs to its theme and is saved with it, so an exported theme keeps its sequences.

### How to make a sequence

**Before you start:** a sequence plays presets you've already saved, so the theme needs at least two presets. If it doesn't have them yet, see [Presets](Presets). This example uses the theme "A Rainy Day... Or is it?" and its presets "Were those sprinkles?", "Mild Summer Storm" and "Heavy Summer Storm", to make a storm that builds.

![Step 1](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/make-sequence-1.png)

**1:** Start on the **Channels** page, the page Sonorium opens on. Click **Themes** in the menu on the left.

The Themes page lists every theme as a card. Each card shows the theme's icon, name, how many tracks it has, and its categories.

![Step 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/make-sequence-2.png)

**2:** On the card of the theme you want, click **Edit**. The Theme Editor opens over the page.

![Steps 3 and 4](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/make-sequence-3.png)

**3:** Click **Sequences**, above the list of tracks. A menu opens. Its top part lists the theme's sequences, if it has any (the number on the button is how many). Its bottom part, **Theme defaults**, holds the times a new sequence starts with.

**4:** In the menu, click **Add sequence…**. The **Add sequence** window opens.

![Steps 5, 6 and 7](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/make-sequence-4.png)

The window has three parts:
- At the top: the sequence's **Name**, **Time on each preset** (each preset plays for a random number of minutes between the two values), **Ramp** (how many seconds the glide from one preset to the next takes), and **At the end** (what happens after the last preset: play the list backwards, start again from the first, or stop on the last).
- In the middle: **Presets**, the list of presets the sequence plays, in order. It starts empty.
- At the bottom: a summary of the sequence, and the **Save** and **Cancel** buttons. Until the list holds at least two presets, the summary reads "Add at least 2 presets" and there is nothing to save.

**5:** Click the **Name** box and type a name for the sequence, for example "Storm rolls in".

**6:** Click **Add preset**. A menu lists the theme's presets. The ★ marks the theme's default preset.

**7:** Click the preset that should play first. It is added to the list.

Repeat steps 6 and 7 for each preset, in the order they should play. You can also change **Time on each preset**, **Ramp** and **At the end** now, or leave the values from the theme's defaults.

![Step 8](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/make-sequence-5.png)

As presets are added, the bar above the list shows the order they play in, with an arrow between each. With **At the end** set to **Reverse**, a **reverse** mark at the end shows that the sequence plays the list backwards after the last preset. The summary at the bottom now reads, for example, "3 presets · 5–15 min each · 30 s ramp".

To change the order, drag a preset by the handle on its left, or use the ⋯ button on its right.

**8:** Click **Save**. The sequence is saved straight away; you don't need to click **Save theme** afterwards. It now appears in the **Preset** menu of every channel playing this theme, after the presets, marked with the sequence icon (a square, a triangle and a circle).

### How to play a sequence

![Steps 1 and 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/play-sequence-1.png)

**1:** On the **Channels** page, click the channel's **Preset** box. The list shows the theme's presets, then its sequences, marked with the sequence icon (a square, a triangle and a circle).

**2:** Click the sequence.

![Step 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/play-sequence-2.png)

The line under the boxes now shows which step of the sequence is playing, for example "Step 1 of 3: Were those sprinkles?". While the channel plays, it also counts down to the next step. **Next** skips to the next step straight away.

**3:** Click **Play** if the channel isn't playing yet.

Picking a preset in the **Preset** box stops the sequence. In Home Assistant, sequences are options of the channel's Preset select, named "*sequence name* (sequence)" (see [MQTT Entities](MQTT-Entities#preset-select)).

### Changing how a step plays: While playing

Each step of a sequence normally plays its preset exactly as it was saved. **While playing** lets one sequence play a step differently, without changing the preset itself. Other sequences, and channels that pick the preset directly, still get the preset as saved.

For example, "Heavy Summer Storm" might be used in two sequences. In one of them you want the wind quieter during that step. You change the wind's volume in that step's While playing view, and only that sequence is affected.

![Step 1](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/make-sequence-1.png)

**1:** On the **Channels** page, click **Themes** in the menu on the left.

![Step 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/make-sequence-2.png)

**2:** On the theme's card, click **Edit**.

![Steps 3 and 4](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/while-playing-3.png)

**3:** Click **Sequences**, above the list of tracks.

**4:** In the menu, click the sequence. The **Edit sequence** window opens.

![Steps 5 and 6](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/while-playing-4.png)

**5:** On the step you want to change, click the **⋯** button at the right of its row.

**6:** In the menu, click **Advanced…**.

![Step 7](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/while-playing-5.png)

**7:** The window that opens is titled with the step's preset and its place in the sequence. It has three tabs; **While playing** is the first, and is already selected.

The While playing tab lists the theme's tracks exactly as the Theme Editor does, with the same controls. Every value starts as the preset's value. Change any of them, and the changed value is shown in green; anything you don't change keeps following the preset, even if the preset is edited later. The number on the tab counts how many values this step changes.

- **Revert changes** (top right, and in each track's and group's ⋯ menu) puts back the values as they were when **Save** was last clicked.
- Setting a value back to the preset's value counts as unchanged again.
- Click **Save** to keep the changes. Channels playing this step follow them straight away.

### Advanced transitions

The **Coming in** and **Leaving** tabs of the same window control how tracks change when the step starts and ends. Without them, every track simply moves to its new level over the sequence's Ramp. With them, a track can arrive in gusts, start far away and come closer, or finish what it's playing before it stops. Styles can be combined, and a change can start up to 90 seconds before the step.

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

---

## Playlists

### What a playlist is

A playlist is a list of themes that play one after another on a channel. Each entry is a theme, and can also name one of that theme's presets or sequences. An entry without one plays the theme's default settings.

A playlist has these settings:

- **Play each entry:** each entry plays for a random number of minutes between the two values, picked fresh each time.
- **Order:** **In order** plays the entries as listed; **Shuffle** mixes the order on every pass, never playing the same theme twice in a row.
- **Repeat:** on, the playlist starts over after the last entry. Off, the channel stops after the last entry.
- **Fit sequences into the playlist time:** normally a sequence entry plays the whole sequence once, however long that takes, before the playlist moves on. With this on, a sequence entry gets the same time as any other entry, and its steps are shortened or lengthened to fit.

Each new entry crossfades in from the last. A channel remembers its playlist and where it is in it, so a stopped channel carries on from the entry it was on.

Playlists are not part of any theme. They are listed on the **Playlists** page, and any channel can play any playlist.

### How to make a playlist

![Step 1](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/make-playlist-1.png)

**1:** On the **Channels** page, click **Playlists** in the menu on the left.

![Step 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/make-playlist-2.png)

**2:** Click **Add playlist** in the top right. The **Add playlist** window opens.

![Steps 3 and 4](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/make-playlist-3.png)

**3:** Click the **Name** box and type a name for the playlist, for example "Evening".

The settings under the name are described in [What a playlist is](#what-a-playlist-is). You can change them now or later.

**4:** Click **Add entry**. An empty entry is added to the list.

![Steps 5 and 6](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/make-playlist-4.png)

**5:** Click the entry's **Choose theme** box. A list of your themes opens.

**6:** Click the theme for this entry.

![Steps 7 and 8](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/make-playlist-5.png)

**7:** To play one of the theme's presets or sequences instead of its default settings, click the **Preset or sequence** box.

**8:** Click the preset or sequence. Sequences are marked with the sequence icon.

Repeat steps 4 to 8 for each theme. To change the order, drag an entry by the handle on its left, or use the **⋯** button on its right.

![Step 9](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/make-playlist-6.png)

**9:** Click **Add playlist**. The bottom of the window shows how many entries the playlist has and how long one pass takes.

### How to play a playlist

![Step 1](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/play-playlist-1.png)

**1:** On the **Channels** page, click the playlist button to the right of the channel's boxes (the lower of the two buttons). The boxes change to **Playlist** and **Playing**, and the list of playlists opens.

![Step 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/play-playlist-2.png)

**2:** Click the playlist.

![Step 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/play-playlist-3.png)

**3:** Click **Play** if the channel isn't playing yet.

The **Playing** box shows the entry's theme and preset or sequence. The line under the boxes shows which entry is playing, for example "Entry 1 of 2". While the channel plays, it also counts down to the next entry. **Next** skips to the next entry straight away.

To go back to playing a single theme, click the palette button (the upper of the two buttons) and choose a theme.

In Home Assistant, each channel has a **Playlist** select, a **Next** button and a **Step** sensor (see [MQTT Entities](MQTT-Entities#playlist-select)).

### Theme cycling

Versions before 1.6.1 could cycle a channel through themes. The first time 1.6.1 starts, each channel's theme cycling is turned into a playlist, once.

---

## See also

- [Presets](Presets): the steps of a sequence.
- [Track Settings](Track-Settings): the controls in the While playing view.
- [API Reference](API-Reference#sequences-and-playlists): sequences and playlists over the REST API.
