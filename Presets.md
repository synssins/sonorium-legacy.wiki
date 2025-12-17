# Presets

Presets let you save and recall track configurations for a theme. Create multiple versions of the same theme—a calm version, an intense version, a focus-friendly version—and switch between them instantly.

## What's in a Preset?

A preset saves all track settings for a theme:
- Volume levels
- Presence values
- Playback modes (Continuous, Sparse, Presence, Auto)
- Gapless loop settings
- Exclusive flags
- Mute states

Presets do **not** save:
- Which speakers are selected
- Channel volume
- Theme metadata (name, categories, icon)

---

## Why Use Presets?

The same collection of audio files can create very different moods depending on settings.

**Example: A "Rainstorm" theme with three presets:**

| Preset | Description | Settings |
|--------|-------------|----------|
| **Light Rain** | Gentle background | Thunder muted, rain at 60% presence, wind at 30% |
| **Heavy Storm** | Dramatic atmosphere | Thunder at 40% presence (Sparse), rain at 100%, wind at 80% |
| **Sleep Mode** | Non-distracting | Only steady rain at 50% presence, everything else muted |

Instead of creating three separate themes, you create one theme with three presets.

---

## Creating a Preset

1. Open a theme in the Track Mixer (click Edit on the Themes page)
2. Adjust track settings to your liking
3. Click **Save Preset**
4. Enter a name (e.g., "Calm Evening", "Work Mode", "Full Intensity")
5. Click Save

Your preset is now saved and available from:
- The theme's preset dropdown in the editor
- Channel cards (quick preset selection without opening the editor)

---

## Loading a Preset

### From the Theme Editor
1. Edit the theme
2. Use the **Preset** dropdown at the top
3. Select a preset to apply its settings

### From a Channel Card
1. On the Channels page, find a channel playing this theme
2. Click the preset dropdown on the channel card
3. Select a preset—it applies immediately to the playing audio

This is the fastest way to change a theme's mood without interrupting playback.

---

## Managing Presets

### Update an Existing Preset
1. Load the preset
2. Make changes to track settings
3. Click **Save Preset**
4. Select the existing preset name
5. Confirm to overwrite

### Rename a Preset
1. Edit the theme
2. Find the preset in the list
3. Click the rename (pencil) icon
4. Enter the new name

### Delete a Preset
1. Edit the theme
2. Find the preset in the list
3. Click the delete (trash) icon
4. Confirm deletion

---

## Default Preset

Set a preset to load automatically when the theme is selected:

1. Edit the theme
2. Find your preset
3. Click **Set as Default** (star icon)
4. The star fills in to indicate it's the default

When you select this theme for a channel, the default preset's settings are applied automatically.

### Clearing the Default
Click the filled star on the current default preset to remove default status. The theme will load with its base settings instead.

---

## Sharing Presets

### Export a Preset
1. Edit the theme
2. Find your preset
3. Click the export (download) icon
4. A JSON file downloads

### Import a Preset
1. Edit the theme
2. Click **Import Preset**
3. Select a preset JSON file
4. The preset is added to this theme

### Presets in Theme Exports
When you export a theme as a zip file, all presets are included in the metadata.json. Anyone who imports your theme gets your presets too!

---

## Preset Ideas

### Work vs. Relaxation
Create two presets for the same nature theme:
- **Work Mode:** Mute occasional distracting sounds (bird calls, thunder), keep steady background (rain, wind) at lower presence
- **Relaxation:** Enable all sounds at higher presence for full immersive experience

### Time of Day
For a forest theme:
- **Morning:** High presence for morning birds, low for owls and insects
- **Afternoon:** Moderate birds, add cicadas or insects
- **Evening:** Low presence for birds, high for crickets, owls, and frogs

### Intensity Levels
For a storm theme:
- **Distant Storm:** Low thunder presence (10%), light rain
- **Approaching Storm:** Medium thunder (30%), increasing wind
- **Direct Hit:** High thunder (50%), heavy rain, strong wind
- **Aftermath:** Light rain, no thunder, calming

### Focus Variations
For any theme:
- **Deep Focus:** Only continuous, non-distracting sounds. Disable all sparse/accent sounds
- **Light Background:** All sounds at 30-50% presence for subtle ambience
- **Full Immersion:** Everything enabled at designed levels

### Dynamic Weather
For a rain theme with Presence mode tracks:
- **Steady Rain:** Rain tracks at 90-100% presence, minimal variation
- **Variable Weather:** Rain at 60-70% presence so it fades in and out
- **Clearing Storm:** Low rain presence (30%), sun/birds fading in

---

## Tips

1. **Name presets descriptively** - "Calm Morning" is better than "Preset 1"
2. **Set a sensible default** - The preset most people would want when first selecting the theme
3. **Include presets when sharing** - They showcase what your theme can do
4. **Use channel preset selection** - Much faster than opening the theme editor every time
5. **Think about context** - A preset for working, one for sleeping, one for relaxing
6. **Use Presence mode in presets** - The same track with different presence percentages creates very different feels
