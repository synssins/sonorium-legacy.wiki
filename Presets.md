# Presets

Presets let you save and recall track configurations for a theme. Create multiple versions of the same theme—a calm version, an intense version, a focus-friendly version—and switch between them instantly.

## What's in a Preset?

A preset saves all track settings for a theme:
- Volume levels
- Presence values
- Playback modes
- Seamless loop settings
- Exclusive flags
- Mute states

Presets do **not** save:
- Which speakers are selected
- Channel volume
- Theme metadata (name, categories, icon)

---

## Creating a Preset

1. Open a theme in the Track Mixer (click Edit on the Themes page)
2. Adjust track settings to your liking
3. Click **Save Preset**
4. Enter a name (e.g., "Calm Evening", "Work Mode", "Full Intensity")
5. Click Save

Your preset is now saved and available from:
- The theme's preset dropdown
- Channel cards (quick preset selection)

---

## Loading a Preset

### From the Theme Editor
1. Edit the theme
2. Use the **Preset** dropdown at the top
3. Select a preset to apply its settings

### From a Channel Card
1. On the Channels page, find a channel playing this theme
2. Click the preset dropdown on the channel card
3. Select a preset—it applies immediately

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

## Preset Use Cases

### Work vs. Relaxation
Create two presets for the same nature theme:
- **Work Mode:** Mute distracting sounds (birds, animals), keep steady background (rain, wind)
- **Relaxation:** Enable all sounds at full presence for immersive experience

### Time of Day
For a forest theme:
- **Morning:** High presence for birds, low for insects
- **Evening:** Low presence for birds, high for crickets and owls

### Intensity Levels
For a storm theme:
- **Light Rain:** Low thunder presence, moderate rain
- **Thunderstorm:** High thunder presence, heavy rain, add wind
- **Hurricane:** Everything at maximum!

### Focus Variations
- **Deep Focus:** Only continuous, non-distracting sounds
- **Light Background:** All sounds at reduced presence
- **Silence:** All tracks muted (useful as a "pause" state)

---

## Tips

1. **Name presets descriptively** - "Calm" is better than "Preset 1"
2. **Set a sensible default** - The preset most people would want first
3. **Include presets when sharing themes** - They showcase your theme's versatility
4. **Use channel preset selection** - Faster than opening the theme editor
5. **Presets are per-theme** - Each theme has its own set of presets
