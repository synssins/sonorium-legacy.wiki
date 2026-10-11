# Track Settings

This page explains how Sonorium decides when, and how loudly, each sound file in a theme plays. You set all of it in the **Theme Editor**: open **Themes**, find the theme, and click **Edit**.

![Edit Theme](https://raw.githubusercontent.com/synssins/sonorium/main/screenshots/Theme_Editor.png)

Short versions of these explanations are in the editor itself, behind the **?** button.

---

## Overview

A theme is a set of sound files (tracks) that Sonorium mixes into one stream. Think of it as a small band: each track is a player, and the settings on this page are the instructions you hand each player. Some play the whole time, some only now and then, and some get louder and quieter as they go.

Every track has a **mode**, and the mode decides which **section** of the editor the track sits in:

| Section | What the track does | Typical sounds |
|---|---|---|
| **Unassigned** | Nothing. It is stored in the theme but not played. | New uploads, waiting to be sorted |
| **Background** | Plays all the time, on a smooth loop | Steady rain, a fire, room tone |
| **Intermittent** | Plays once, goes quiet for a while, then plays again | A bird call, a thunder crack, a door |
| **Ebb & Flow** | Plays all the time, moving at random between a minimum and maximum volume | Wind, surf, rain that gusts |

To change how a track plays, change its **Mode**, or drag it into another section. The track moves to that section straight away.

---

## Unassigned

**What it is:** a holding area. Files you upload, and files you link from another theme, land here first.

**Why it exists:** so a new file doesn't start playing in the middle of your mix before you've decided what it should do. Nothing in Unassigned is ever played.

**What to do:** pick the file's Mode, or drag it into a section or a group.

---

## Background

**What it does:** the track plays continuously. When the file reaches its end, Sonorium blends the end into the start (a crossfade) so you don't hear a seam.

**Use it for:** the base layer of a scene, the sound that is always there. One or two Background tracks are usually enough.

**Settings:**
- **Volume:** the track's level in the mix.
- **Gapless** (in the track's ⋯ menu): loops the file end-to-start with no crossfade. Use it only for files that were made to loop perfectly. If you hear a click at the loop point, turn it off.

### Merry-go-round groups

**What it does:** a Background group plays one file at a time and crossfades into another file from the group, picked at random. It never picks the same file twice in a row. It works like a DJ's segue, blending one record into the next: the sound never stops, but it never repeats the same way.

**Use it for:** several recordings of the same scene (three different recordings of a forest, for example). Together they make one long bed of sound that doesn't loop noticeably. A single file in the group crossfades into itself.

**Settings:**
- **Crossfade** (under the group's name): how many seconds one file overlaps the next. If a recording fades in and out on its own, set the Crossfade at least as long as that fade, so the next file is already playing while this one fades away.
- **Volume** and **Mute** apply to every track in the group.

---

## Intermittent

**What it does:** the track plays its file once, from start to finish, then stays silent for a while before playing again.

**Use it for:** short sounds that would be annoying on a loop. A three-second bird call repeated back to back sounds like a broken record; heard every few minutes, it sounds like a bird.

**Settings:**
- **Interval:** how long the track waits between plays. Higher means it comes back sooner.

### How Interval sets the wait

| Interval | Wait between plays |
|---|---|
| 100% | about 3 minutes |
| 50% | about 16 minutes |
| 10% | about 27 minutes |
| 0% | about 30 minutes |

Each wait is varied by up to 30% either way, so a track doesn't play on a fixed beat.

### Intermittent groups

**What it does:** an Intermittent group lets only one of its tracks play at a time. Think of a talking stick: only the track holding it can play, and it passes the stick on when its file ends. Tracks never overlap.

**Use it for:** sounds that shouldn't pile up. Three thunder cracks at once sound fake; one at a time sounds like a storm. Songs from one musician are another example: a lute player can't play two songs at once.

**How the next track is picked (Weight):** each time a track plays, it gets "heavier" and is less likely to be picked next. The weight wears off as other tracks play. The same track never plays twice in a row. Inside a group, a track's **Interval** sets how fast its weight wears off: higher means it comes round again sooner.

**Settings:**
- **Gap** (under the group's name): after a track finishes, the group waits a random time in this range (in minutes) before the next one starts. Different groups don't wait for each other. Presets can each set their own Gap, so one preset can bring the thunder more often than another.
- **Volume**, **Interval** and **Mute** apply to every track in the group.

**Example: a tavern.** The tavern theme has chatter and a fireplace in Background, and three lute songs in an Intermittent group called "Lute". The chatter and fire play all the time. Now and then one lute song plays, start to finish. When it ends, the group waits its Gap, then picks another song. You never hear two lute songs at once, and never the same song twice in a row.

---

## Ebb & Flow

Tracks can be configured with a minimum and maximum volume, and will automatically move to any value between those two limits randomly for a period of time. This interval is controlled by the Duration and Rise sliders.

Duration increases or decreases the amount of time the track is at a value, while the Rise increases or decreases the speed at which the track reaches that value.

**Example:** An audio file for a steady wind will become monotonous at a single volume for long periods of time. Real wind usually fluctuates. On a breezy day, you will get steady breezes and intermittent gusts of wind.

**A steady breeze:** a narrow volume range, a longer Duration, and a Gradual Rise. The wind stays near one level and drifts slowly between values.

![A breeze, configured](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/ebb-flow-breeze.png)

**Gusts of wind:** a wide volume range, a shorter Duration, and a Sudden Rise. The wind jumps up quickly, holds briefly, and drops back.

![A gust, configured](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/ebb-flow-gust.png)

Two copies of the same wind recording, one set as a breeze and one as gusts, give you both on the same breezy day.

**Settings:**
- **Volume:** the slider has two knobs: the left one is the minimum volume, the right one the maximum.
- **Duration:** on the track's row, from **Shorter** to **Longer**.

In the track's ⋯ menu:
- **Rise:** from **Gradual** to **Sudden**.
- **Pause between plays:** off, the file loops and is always heard. On, the track plays the file once, fades out at the end, and goes quiet before it comes back. Rain on a tin roof that comes and goes is a good example.
- **Pause:** when Pause between plays is on, how long the track stays quiet, in seconds. Each pause is picked at random between the two numbers (600 is 10 minutes). It also staggers when tracks first start, so they don't all begin at once.

### Ebb & Flow groups

**What it does:** every file in the group plays at once, each moving between its own minimum and maximum volume. Each file keeps its own settings; the group's **Volume** and **Duration** turn them all down together.

**Pause between plays** (under the group's name): on, every file in the group pauses between plays, at staggered times, so at least one is always playing. The group as a whole is never silent. Off, each file follows its own Pause between plays setting, so you can keep one file always playing and let the others come and go.

**Same Rise for every file** (the group's ⋯ menu): one Rise setting for the whole group, instead of each file's own.

---

## Fade in and Fade out

**What it does:** some recordings start or end abruptly, with a click or a sudden cut. **Fade in** and **Fade out** (in the track's ⋯ menu) soften them: the file fades in over that many seconds each time it starts, and fades out each time it ends, including every loop.

**Leave them empty** for sounds that should hit hard, like a thunder crack. Empty means off.

Sequences and advanced transitions use these fades too.

---

## Moving and organizing tracks

- **Move a track:** drag it to another section or group, or use **Move to** in its ⋯ menu.
- **Make a group:** click the section's **New group**, or **New group** in a track's ⋯ menu.
- **Rename a group:** double-click its name, or use its ⋯ menu.
- **Delete a group:** your files are not deleted. They move back into the section.
- **Reset track / Reset all:** put one track, or every track and group, back to default settings.

A group is a subfolder of the theme's folder on disk.

---

## Files from another theme

You can use a sound from another theme without copying it. Click **Add from another theme** above the track list, pick the theme, and tick the files you want. A linked file still lives in its own theme; this theme just plays it.

Linked files start in **Unassigned**, and from there they can go anywhere your own files can. If the original file is deleted, the link shows **Missing**.

Presets can turn linked files on and other tracks off, like rain that silences the crickets. A preset that turns on a linked file is marked ⚭. See [Themes](Themes#files-from-another-theme) for an example.

---

## Mute

**Mute** silences a track but keeps all its settings. When the mute button or a preset turns a track on or off, it fades in or out over 3 seconds instead of cutting.

---

## Saving

- **Live:** changes are heard on speakers playing this theme, and on this device with Preview mix.
- **Cancel:** Reverts unsaved changes.
- **Save Preset:** Saves loaded preset
- **Save Theme:** Saves theme with all changes (presets, name, etc) Required after saving a preset.
- **New:** makes a new preset from the current mix.

See [Presets](Presets) for saving mixes, and [Sequences and Playlists](Sequences-and-Playlists) for playing presets one after another.

---

## Older names

Before 1.5.0, Background was called Continuous, Intermittent was Sparse, and Ebb & Flow was Presence. In 1.6.1, the Auto mode and Intrusion groups are retired, and Ebb & Flow's Interval slider became **Duration**, which works the other way round (higher means slower). Themes are converted automatically the first time 1.6.1 starts.

---

## Recipe: building a realistic soundscape

1. **Base layer.** Pick one or two steady sounds that set the scene (forest ambience, ocean, traffic hum) and put them in **Background**.
2. **Movement.** Pick two or three sounds that should swell and ease off (wind in the leaves, a bird chorus, closer waves). Put them in **Ebb & Flow** and set their Duration and Rise. Turn on Pause between plays for sounds that should come and go completely.
3. **Accents.** Pick a few short sounds (a bird call, a branch snapping, a dog barking) and put them in **Intermittent** at 15–40% Interval.
4. **Groups.** Put similar accents in an Intermittent group so they take turns. Put several recordings of the same scene in a Background group for one continuous bed.
5. **Balance.** Play the mix (**Preview mix** plays it in your browser) and adjust volumes until no single sound takes over.
6. **Save a preset.** Then make variations, like "Daytime" and "Nighttime", or "Calm" and "Stormy". A [sequence](Sequences-and-Playlists) can glide from one to the next.
