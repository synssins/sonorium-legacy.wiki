# Track Settings

The Theme Editor lets you customize how each audio file plays within a theme. This is where you create realistic, dynamic soundscapes instead of repetitive loops.

![Edit Theme](https://raw.githubusercontent.com/synssins/sonorium/main/screenshots/Theme_Editor.png)

## Opening the Theme Editor

1. Go to the **Themes** page
2. Find your theme and click **Edit**
3. Tracks sit in sections by how they play: **Unassigned**, **Background**, **Intermittent** and **Ebb & Flow**

A theme is a set of tracks (sound files) mixed together. Each track has a **mode**, a **volume** and an **interval**. The **?** button in the editor explains sections, modes, groups, sequences and saving.

![Theme Editor help](https://raw.githubusercontent.com/synssins/sonorium/main/screenshots/Theme_Editor_Help.png)

---

## Sections

These are the same words as the **?** help in the Theme Editor.

- **Sections:** tracks sit in sections by how they play: Background, Intermittent and Ebb & Flow. Every section is always there, even empty. Change a track's Mode, or drag it to another section or into a group in one, and it moves there and plays that way. A track in a group plays its group's way: drag it out to change it.
- **Unassigned:** uploads and files added from another theme start here. Nothing here plays. Pick each file's Mode, or drag it into a section or a group.
- **Groups:** a group belongs to its section and plays that section's way: Background groups are Merry-go-round, Intermittent groups take turns, Ebb & Flow groups play every file at once. Make one with the section's New group.
- **Files from another theme:** a linked file goes anywhere your own files can. A preset that turns one on shows ⚭.

Each section has its own column headings and its own **New group**.

---

## Modes

- **Background:** plays all the time, looping smoothly. Rain, wind, a fire.
- **Intermittent:** plays once, then goes quiet before playing again. *Interval* sets the wait. In a group, the group decides when it plays. Bird calls, a thunder crack, a door.
- **Ebb & Flow:** always heard, but never at one level: it rises and falls between the two knobs of its Volume slider, gliding from one level to the next, never the same way twice. *Duration* sets how long each rise and fall takes, from shorter to longer. Wind, surf, rain that gusts.
- **Rise:** in an Ebb & Flow track's ⋯ menu: how fast it rises. Gradual rises as smoothly as it falls. Sudden jumps up quickly and eases back down, like gusts of wind or waves on rocks. A group can set the same Rise for every file.
- **Pause between plays:** in an Ebb & Flow track's ⋯ menu. Off, the file loops and is always heard, rising and falling. On, it plays once from start to finish, still rising and falling, fades out at its end, then pauses before it comes back. Rain on a tin roof that comes and goes.
- **Pause:** how long it stays quiet, in seconds, picked at random between the two numbers each time (600 is 10 minutes). It also staggers when tracks first start, so they don't all begin together.
- **Fade in / Fade out:** for a file that starts or ends abruptly. In the track's ⋯ menu, set how many seconds it fades in each time it starts, and fades out each time it ends, including each loop. Empty is off. Sequences and advanced transitions use them too.

Before 1.5.0, Background was called Continuous, Intermittent was Sparse, and Ebb & Flow was Presence. **Auto** is retired in 1.7.0: each Auto track became the mode it was playing as.

![Ebb & Flow](https://raw.githubusercontent.com/synssins/sonorium/main/screenshots/Ebb_Flow.png)

---

## Volume

**What it does:** Controls how loud a track is relative to other tracks in the theme.

**Range:** 0% to 100%

- Lower the volume of dominant sounds (like loud rain) to let subtle sounds (like distant birds) come through
- Raise the volume of quiet tracks that get lost in the mix
- Use the Mute toggle to silence a track without losing its settings

An **Ebb & Flow** track's Volume slider has two knobs: its level rises and falls between them.

---

## Interval and Duration

The second slider means different things in different sections:

| Where | Slider | What it sets |
|------|--------|--------------|
| **Background** | - | Nothing; it plays all the time |
| **Intermittent** | Interval | How long to wait between plays (lower = longer waits) |
| **Ebb & Flow** | Duration | How long each rise and fall takes, from shorter to longer |
| **In an Intermittent group** | Interval | How fast the track's weight wears off (see [Groups](#groups)) |

Before 1.7.0, Ebb & Flow's slider was called Interval and meant the opposite (higher was quicker). Your themes are converted the first time 1.7.0 starts.

### Intermittent timing

| Interval | Approximate Wait Between Plays |
|----------|-------------------------------|
| 100% | ~3 minutes |
| 50% | ~15 minutes |
| 10% | ~27 minutes |

*Actual timing varies by ±30% to feel more natural.*

**Example uses:**
- `thunder_crack.mp3` at 20% Interval - Occasional thunder, not constant
- `bird_call.mp3` at 40% Interval - Birds chirp now and then
- `door_creak.mp3` at 15% Interval - Rare creaky door in a haunted house theme

**Why Intermittent exists:** A 3-second bird call looping every 3 seconds sounds ridiculous. Intermittent lets short sounds appear naturally without overwhelming the mix.

---

## Ebb & Flow Examples

**Dynamic rainstorm**
- `rain_light.mp3` - Background (always there as a base layer)
- `rain_heavy.mp3` - **Ebb & Flow**, Volume knobs far apart: heavy rain swells and eases off
- `rain_on_tin_roof.mp3` - **Ebb & Flow** with **Pause between plays**: comes and goes

**Windy coast**
- `surf.mp3` - **Ebb & Flow**, a longer Duration: slow waves
- `wind_gusts.mp3` - **Ebb & Flow**, Rise set toward **Sudden**: gusts that jump up and ease back down

**Forest at dawn**
- `forest_base.mp3` - Background
- `morning_birds.mp3` - **Ebb & Flow**: the chorus swells and fades
- `distant_owl.mp3` - Intermittent at 15% Interval

---

## Gapless Loop

**Where:** in the ⋯ menu of a Background track outside groups.

**What it does:** When enabled, the track loops without any crossfade blending—the end connects directly to the start.

- **Enabled:** For audio files made to loop perfectly
- **Disabled:** For most files—Sonorium's crossfade creates smooth transitions

**Tip:** If you hear a "pop" or click at the loop point with Gapless enabled, disable it and let Sonorium's crossfade smooth the transition instead.

---

## Groups

A group is a folder inside the theme. It belongs to its section and plays that section's way.

- **Take turns:** a group is a folder of tracks. In an Intermittent group only one plays at a time, never overlapping. Use it for sounds that shouldn't pile up, like thunder cracks or songs from one musician.
- **Group mode:** Intermittent plays one track at a time with a gap; Merry-go-round makes a continuous bed; Ebb & Flow plays every file at once, each rising and falling.
- **Gap:** after a track finishes, the group waits a random time in this range (minutes) before the next one starts. Different groups don't wait for each other.
- **Intermittent group:** on its turn, a track plays its whole file once, start to finish, then hands over. Background and Ebb & Flow are for the ambience outside Intermittent groups.
- **Merry-go-round:** one file plays, then crossfades into another picked at random, never the same one twice in a row. Crossfade sets the overlap. One file crossfades into itself. Use 3 or more files of the same scene for a bed that never repeats the same way.
- **Ebb & Flow group:** every file plays at once, each rising and falling on its own. Each file keeps its own settings; the group's Volume and *Duration* scale them down. With the group's Pause between plays on, every file pauses between plays, at staggered times, so at least one is always playing. Off, each file follows its own Pause between plays.
- **Weight:** each time a track plays, it gets heavier and is less likely to be picked next. The weight wears off as other tracks play. The same track never plays twice in a row.
- **Interval:** how fast a track's weight wears off. Higher comes back sooner; lower plays less often.
- **Group volume, interval, mute:** scale every track in the group.
- **Moving tracks:** drag a track onto a group, or use its ⋯ menu.
- **Deleting a group:** keeps its files; they move back into its section.

On disk, a group is a subfolder of the theme folder. Groups replace the old per-track **Exclusive** switch. A group's Intermittent **Gap** is saved in presets, so one preset can bring the thunder more often than another.

### Merry-go-round (Background groups)

A Merry-go-round group turns a few recordings of the same scene into one continuous bed. **Crossfade** (seconds, under the group's name) sets the overlap.

**Recordings that fade in and out on their own:** set the Crossfade at least as long as the file's fade, so the next file is already playing while this one fades.

### Example: Medieval Tavern

Your tavern theme has three different lute melodies in an Intermittent group called "Lute":
- `Lute/lute_greensleeves.mp3`
- `Lute/lute_folk_song.mp3`
- `Lute/lute_ballad.mp3`

And sounds outside the group:
- `pub_chatter.mp3` - Background
- `fireplace.mp3` - Background
- `door_opening.mp3` - Intermittent

**What happens:** The pub chatter and fireplace play all the time. Now and then one lute song plays, whole, start to finish. When it ends, the group waits its gap, then picks another song. You never hear two lute songs at once, and the same song never plays twice in a row.

---

## Files from Another Theme

- **Linked file:** plays here but stays in its own theme. Add one with Add from another theme above the list; it starts in Unassigned. If the file is gone, it shows Missing.
- **Presets:** turn linked files on and other tracks off, like rain that mutes the crickets. A preset that turns a linked file on shows ⚭.

Intrusion groups are retired in 1.7.0: a linked file is an ordinary file that can sit in any section or group. See [Themes](Themes#files-from-another-theme) for an example.

---

## Mute Toggle

**What it does:** Silences a track without removing it from the theme. Its settings are kept.

When the mute button or a preset turns a track on or off, it fades in or out over 3 seconds instead of cutting.

---

## Saving Your Settings

- **Live:** changes are heard on speakers playing this theme, and on this device with Preview mix.
- **Cancel:** Reverts unsaved changes.
- **Save Preset:** Saves loaded preset
- **Save Theme:** Saves theme with all changes (presets, name, etc) Required after saving a preset.
- **New:** makes a new preset from the current mix.

**Revert changes** puts settings back as they were when Save was last pressed.

See [Presets](Presets) for saving mixes, and [Sequences and Playlists](Sequences-and-Playlists) for playing presets one after another.

---

## Recipe: Building a Realistic Soundscape

### 1. Start with a base layer
Choose 1-2 steady sounds that establish the environment (forest ambience, ocean waves, traffic hum). Put them in **Background**.

### 2. Add sounds that rise and fall
Choose 2-3 sounds that should swell and ease off (wind through leaves, a bird chorus, closer wave crashes). Put them in **Ebb & Flow** and set their Duration and Rise. Use **Pause between plays** for sounds that should come and go.

### 3. Add occasional accents
Choose 1-3 short sounds that punctuate the atmosphere (a bird call, a branch crack, a dog bark). Put them in **Intermittent** at 15-40% Interval.

### 4. Consider groups
If you have several similar accents (different bird calls, various car horns), put them in an Intermittent group so they take turns and don't pile up. If you have a few recordings of the same scene, put them in a Background group (Merry-go-round) for one continuous bed.

### 5. Balance volumes
Play the mix (**Preview mix** plays it on your device) and adjust volumes so no single sound dominates unless intentional.

### 6. Save as preset
Once you're happy, save a preset. Then try variations, like "Daytime" vs "Nighttime", or "Calm" vs "Stormy". A [sequence](Sequences-and-Playlists) can then glide from one to the next.
