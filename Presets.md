# Presets

Presets let you save and recall track configurations for a theme. Create multiple versions of the same theme—a calm version, an intense version, a focus-friendly version—and switch between them instantly.

## What's in a Preset?

A preset saves all track settings for a theme:
- Volume levels (for Ebb & Flow, both knobs of the Volume slider)
- Interval (Intermittent) and Duration (Ebb & Flow)
- Playback modes (Background, Intermittent, Ebb & Flow)
- Ebb & Flow's Pause between plays and its Pause range
- Gapless loop settings
- Mute states
- Group volume, interval and mute, and an Intermittent group's **Gap**, so one preset can bring the thunder more often than another

Presets do **not** save:
- Which speakers are selected
- Channel volume
- Theme metadata (name, categories, icon)
- A group's mode and Crossfade (they belong to the theme)
- A file's Fade in and Fade out (they belong to the file)

---

## Why Use Presets?

The same collection of audio files can create very different moods depending on settings.

**Example: A "Rainstorm" theme with three presets:**

| Preset | Description | Settings |
|--------|-------------|----------|
| **Light Rain** | Gentle background | Thunder muted, rain quiet, wind low |
| **Heavy Storm** | Dramatic atmosphere | Thunder at 40% Interval with a short Gap, rain loud, wind gusting (Ebb & Flow) |
| **Sleep Mode** | Non-distracting | Only steady rain, everything else muted |

Instead of creating three separate themes, you create one theme with three presets.

## Each Channel Has Its Own Preset

Each channel keeps its own preset. Two channels can play the same theme with different presets, for example "Sleep Mode" in the bedroom and "Heavy Storm" in the living room. Changing the preset on one channel doesn't change the other. (Before 1.5.0, channels on the same theme shared one preset.)

## Switching Presets

Picking a preset glides the mix to it over 3 seconds: volumes and intervals move smoothly, and tracks it turns on or off fade in or out. A [sequence](Sequences-and-Playlists) glides over its ramp time.

Saving a preset changes channels that are playing it.

---

## Creating a Preset

1. Open a theme in the Theme Editor (click **Edit** on the Themes page)
2. Adjust track settings to your liking
3. In the presets area at the bottom, click **New** (makes a new preset from the current mix)
4. Enter a name (for example "Calm Evening", "Work Mode", "Full Intensity")
5. Click **Save Theme**. This is required after saving a preset.

Your preset is now available from:
- The preset list in the Theme Editor
- Channel cards and the channel editor
- The steps of a [sequence](Sequences-and-Playlists)

---

## Loading a Preset

### From the Theme Editor
1. Edit the theme
2. Pick a preset in the presets area at the bottom
3. Click **Load** to apply its settings

The editor opens with no preset selected, so you don't overwrite one by accident.

### From a Channel Card
1. On the Channels page, find a channel playing this theme
2. Click the preset dropdown on the channel card
3. Select a preset; it applies at once to that channel only

This is the fastest way to change a theme's mood without interrupting playback. **Default settings** plays the theme without a preset.

The theme's sequences are listed after its presets, marked with the sequence icon (square, triangle, circle). Picking one plays its presets in turn; picking a preset stops it. See [Sequences and Playlists](Sequences-and-Playlists).

---

## Managing Presets

### Update an Existing Preset
1. Load the preset
2. Make changes to track settings
3. Click **Save preset** (saves the loaded preset)
4. Click **Save Theme**

### Rename a Preset
1. Edit the theme
2. Pick the preset
3. Open the presets **⋯** menu and pick **Rename**
4. Enter the new name

### Delete a Preset
1. Edit the theme
2. Pick the preset
3. Open the presets **⋯** menu and pick **Delete**
4. Confirm deletion

---

## Default Preset

Set a preset to load automatically when the theme is selected:

1. Edit the theme
2. Pick your preset
3. Click its star, or pick **Set as default** in the presets **⋯** menu
4. The star fills in to show it's the default

When you select this theme for a channel, the default preset's settings are applied automatically.

### Clearing the Default
Click the filled star on the current default preset to remove default status. The theme will load with its base settings instead.

---

## Preset Marks

Two marks show what a preset does:

- **★** marks the default preset.
- **⚭** marks a preset that turns on a file from another theme (see [Files from another theme](Themes#files-from-another-theme)).

A preset with both shows ★ first, then ⚭. The marks show in the Theme Editor, on the channel cards, and in the channel's Edit dialog.

---

## Presets and Files from Another Theme

A preset can bring in sounds from another theme. Linked files start muted, so the theme's own sound doesn't change. A preset turns them on, and can turn other tracks off.

**Example:** a "Campsite" theme links rain from your "Rainy Day" theme. The "Rain" preset turns the rain on and mutes the crickets. Pick it on a channel and the rain fades in while the crickets fade out. See [Themes](Themes#files-from-another-theme) to set this up.

---

## Sharing Presets

### Export a Preset
1. Edit the theme
2. Pick your preset
3. Open the presets **⋯** menu and pick **Export**
4. A JSON file downloads

### Import a Preset
1. Edit the theme
2. Open the presets **⋯** menu and pick **Import**
3. Select a preset JSON file
4. The preset is added to this theme

### Presets in Theme Exports
When you export a theme as a zip file, all presets and sequences are included (in `presets.json`). Anyone who imports your theme gets them too.

---

## Preset Ideas

### Work vs. Relaxation
Create two presets for the same nature theme:
- **Work Mode:** Mute occasional distracting sounds (bird calls, thunder), keep steady background (rain, wind) quieter
- **Relaxation:** Enable all sounds for a full immersive experience

### Time of Day
For a forest theme:
- **Morning:** Morning birds often (high Interval), owls and insects muted
- **Afternoon:** Moderate birds, add cicadas or insects
- **Evening:** Birds rarely, crickets, owls and frogs often

### Intensity Levels
For a storm theme:
- **Distant Storm:** Low thunder Interval (10%), light rain
- **Approaching Storm:** Medium thunder (30%), increasing wind
- **Direct Hit:** High thunder (50%), heavy rain, strong wind
- **Aftermath:** Light rain, no thunder, calming

Put these four in a [sequence](Sequences-and-Playlists) and the storm rolls in, passes over and clears on its own.

### Focus Variations
For any theme:
- **Deep Focus:** Only Background, non-distracting sounds. Mute all Intermittent/accent sounds
- **Light Background:** Accents rare (low Interval), everything quieter, for subtle ambience
- **Full Immersion:** Everything enabled at designed levels

### Dynamic Weather
For a rain theme with Ebb & Flow tracks:
- **Steady Rain:** The two Volume knobs close together, a longer Duration: little variation
- **Variable Weather:** The knobs far apart, so the rain swells and eases off
- **Clearing Storm:** Rain with Pause between plays on, so it comes and goes; birds turned on

---

## Tips

1. **Name presets descriptively** - "Calm Morning" is better than "Preset 1"
2. **Set a sensible default** - The preset most people would want when first selecting the theme
3. **Include presets when sharing** - They showcase what your theme can do
4. **Use channel preset selection** - Much faster than opening the theme editor every time
5. **Think about context** - A preset for working, one for sleeping, one for relaxing
6. **Use Ebb & Flow in presets** - The same track with different Volume knobs and Duration creates very different feels
7. **One preset per channel** - Two channels on one theme can each use a different preset
