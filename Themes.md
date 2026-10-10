# Themes

A theme is a collection of audio files that play together to create an ambient soundscape. This guide covers how to organize, customize, and share themes.

## Theme Basics

### What is a Theme?

A theme is a folder containing audio files that blend together to create an environment. When you play a theme:
- All audio files can play simultaneously (based on their settings)
- Each file plays in its mode: Background, Intermittent, Ebb & Flow or Auto
- You hear a layered soundscape that feels alive and dynamic

**Think of it like this:** A "Rainstorm" theme might contain separate recordings for rain, thunder, wind, and distant traffic. Sonorium mixes these together so you hear a realistic storm—not just a single rain recording on repeat.

### Creating a Theme

1. Go to the **Themes** page
2. Click **Create theme** in the top bar
3. Enter a name (for example "Rainy Day", "Forest Morning", "Coffee Shop")
4. The new theme opens in the Theme Editor, ready for audio

With a category selected on the Themes page, the new theme goes in that category.

### Adding Audio Files

1. Click **Edit** on your theme
2. Use the upload area at the bottom of the Theme Editor
3. Select audio files from your computer
4. Files upload and appear in the track table

A file added while the theme is playing joins the mix at once. A removed file leaves the mix. Nothing restarts.

### The Theme Editor

- **Top:** name, categories and description.
- **Track table:** every track with its mode, volume, interval and mute. Groups are sections you can collapse.
- **Bottom:** upload, and presets.
- **Live changes:** what you change is heard on speakers playing the theme while you edit. **Cancel** reverts unsaved changes; **Save Theme** keeps them and closes.
- **Preview mix** plays the whole theme on the device you're editing from, without touching the speakers.
- **?** explains modes, groups and saving.

### Groups

A group is a folder inside the theme. Each group has a **Mode**, picked in the group's row in the Theme Editor:

- **Intermittent** (the default): one track at a time, with a gap between them.
- **Merry-go-round:** a continuous bed. Each file crossfades into the next.
- **Intrusion:** a layer a preset turns on, like rain over a campsite. It can hold files linked from other themes.

- **Take turns:** a group is a folder of tracks. In an Intermittent group only one plays at a time, never overlapping. Use it for sounds that shouldn't pile up, like thunder cracks or songs from one musician.
- **Group mode:** Intermittent plays one track at a time with a gap; Merry-go-round makes a continuous bed.
- **Gap:** after a track finishes, the group waits a random time in this range (minutes) before the next one starts. Different groups don't wait for each other.
- **Intermittent group:** on its turn, a track plays its whole file once, start to finish, then hands over. Background and Ebb & Flow are for the ambience outside groups.
- **Merry-go-round:** one file plays, then crossfades into another picked at random, never the same one twice in a row. Crossfade sets the overlap. One file crossfades into itself. Use 3 or more files of the same scene for a bed that never repeats the same way.
- **Weight:** each time a track plays, it gets heavier and is less likely to be picked next. The weight wears off as other tracks play. The same track never plays twice in a row.
- **Interval:** how fast a track's weight wears off. Higher comes back sooner; lower plays less often.
- **Deleting a group:** keeps its files; they move back into the theme.

Make a group with **New group** in the Theme Editor, then drag tracks onto it or use a track's ⋯ menu. On disk, a group is a subfolder of the theme folder. Groups replace the old per-track **Exclusive** switch. See [Track Settings](Track-Settings#groups) for more.

### Merry-go-round

A Merry-go-round group turns a few recordings of the same scene into one continuous bed. One file plays, then crossfades into another picked at random, never the same one twice in a row. The group's **Crossfade** (seconds) sets the overlap; it shows under the group's name. A single file crossfades into itself.

**Tip:** use 3 or more recordings of the same scene, for example three rain recordings, for a bed that never repeats the same way.

**Recordings that fade in and out on their own:** played as a plain loop, the theme goes quiet each time the file fades out. Put the file in a Merry-go-round group and set the Crossfade at least as long as the file's fade. The next file (or the same one again) is already playing while this one fades.

### Intrusions

An Intrusion group is a layer a preset turns on, like rain over a campsite or a storm over a tavern. It can hold your own files, or files **linked** from other themes without copying them.

- **Intrusion group:** a group in Intrusion mode, marked 🔗. Its tracks keep their own mode and settings, and it can hold files linked from other themes.
- **Linked file:** plays here but stays in its own theme. Add one with the group's ⋯ › Add from another theme. New links start muted. If the file is gone, it shows Missing.
- **Presets:** turn intrusion tracks on and other tracks off, like rain that mutes the crickets. A preset that turns intrusion tracks on shows ⚭.

**Add files from another theme:**

1. Add a group with **New group** and set its Mode to **Intrusion**.
2. Open the group's **⋯** menu and pick **Add from another theme**.
3. Pick a theme. Its files are listed with a preview button and a checkbox.
4. Tick the files you want and click **Add**.

Linked files start muted, so the theme sounds the same as before. Make a preset that turns them on (and turns off what they replace), then click **Save Theme**.

**Example: rain over a campsite.** Your "Campsite" theme has crickets, a fire and an owl. Add an Intrusion group called Weather and link the rain from your "Rainy Day" theme. Make a preset called "Rain" that turns the rain on and mutes the crickets. With the default preset you hear the campsite. Switch to "Rain" and the rain fades in while the crickets fade out.

**Good to know:**

- A linked file plays from its own theme's folder. Nothing is copied, and the other theme is never changed.
- If the other theme or the file is gone, the track shows **Missing** and doesn't play. Its settings are kept.
- **Remove link** in the track's ⋯ menu removes the file from this theme. The file in the other theme stays.
- Moving a linked file to a normal group, or out to the theme, asks first, then copies the file into this theme.
- Changing an Intrusion group that holds linked files to another mode asks first, then removes its links.
- Exporting a theme copies its linked files into the zip, so a shared theme is complete.

**Supported formats:** MP3, WAV, FLAC, OGG

### Single-File Themes

A theme with just one audio file works great! Sonorium loops it with smooth crossfade blending—perfect for continuous sounds like rain, white noise, or ambient music.

---

## Building Great Themes

### The Layer Approach

The best themes combine different types of sounds:

| Layer Type | Description | Examples | Typical Settings |
|------------|-------------|----------|------------------|
| **Base Layer** | Constant background that establishes the space | Room tone, steady rain, ocean waves, crowd murmur | Background, 100% Interval |
| **Dynamic Layer** | Sounds that come and go naturally | Wind gusts, bird chorus, traffic ebb | Ebb & Flow, 40-70% Interval |
| **Accent Layer** | Brief sounds that add interest | Thunder claps, bird calls, door sounds | Intermittent, 10-40% Interval |
| **Feature Layer** | Optional standout elements | Music, voices, distinctive sounds | Often a group, so they take turns |

### Example: Building a Forest Theme

**Base layers (always playing):**
- `forest_ambience.mp3` - General background hum of forest
- `stream_flowing.mp3` - Nearby water sounds

**Dynamic layers (fade in and out):**
- `bird_chorus.mp3` - Birds singing, fades in and out naturally (Ebb & Flow, 60% Interval)
- `wind_leaves.mp3` - Wind through trees, comes and goes (Ebb & Flow, 50% Interval)

**Accent layers (occasional):**
- `owl_call.mp3` - Distant owl (Intermittent, 20% Interval)
- `woodpecker.mp3` - Woodpecker tapping (Intermittent, 25% Interval)
- `branch_crack.mp3` - Twig snapping (Intermittent, 15% Interval)

**Result:** The forest feels alive. Bird songs swell and fade like real dawn chorus. Wind moves through periodically. Occasional owl calls and branch sounds add surprise without becoming repetitive.

---

## Organizing Themes

### Favorites

Star themes you use frequently:
1. Go to **Themes**
2. Click the star on any theme
3. The **Favorites** chip shows the themes you starred

### Categories

Group related themes together:
1. On the Themes page, open the **⋯** menu and pick **Manage categories** to add categories like "Nature", "Weather", "Urban", "Fantasy"
2. When editing a theme, assign it to categories
3. Tap a category chip to show only its themes

### Icons

Give a theme an icon:
1. Edit a theme
2. Click the theme's icon at the top of the editor
3. Pick an icon from the grid

---

## Theme Metadata

Each theme has a `metadata.json` file that stores:
- Theme name and description
- Icon and categories
- Favorite status
- Track and group settings (volume, interval, mode)

Presets are kept next to it in `presets.json`. Both files follow the theme's files: a new file gets an entry with the default settings, and entries for removed files and group folders are deleted. Themes from before 1.5.0 are converted the first time 1.5.0 starts; the old file is kept as `metadata.json.pre-presets.bak`.

### Renaming Themes

You can rename themes two ways:

**Rename the display name (recommended):**
1. Edit the theme
2. Change the "Name" field
3. The folder name stays the same, but Sonorium shows your custom name

**Rename the folder:**
1. Rename the folder in `/media/sonorium/`
2. Refresh themes in Sonorium
3. Your settings are preserved (thanks to UUID identification)

---

## Importing & Exporting

### Exporting a Theme

Package a theme as a zip file to share or backup:
1. On the Themes page, open a theme's **⋯** menu and pick **Export** (or **Export theme** in the Theme Editor's menu)
2. A zip file downloads containing all audio files and settings

The export includes:
- All audio files
- Files linked from other themes, copied in as normal files of their group
- metadata.json and presets.json (settings, presets, categories)
- Any custom files in the theme folder

### Importing a Theme

Add a theme from a zip file:
1. Go to **Themes**
2. Open the **⋯** menu in the top bar and pick **Import theme**
3. Select a theme zip file
4. The theme is extracted and appears in your library

Imported themes get a new UUID to avoid conflicts with existing themes.

---

## Bundled Starter Themes

Sonorium includes three themes to get you started: Sleigh Ride, Tavern, and "A Rainy Day... Or is it?". Two of them:

### Sleigh Ride
Winter ambience featuring:
- Sleigh bells and jingles
- Horse-drawn carriage sounds
- Gentle snowfall
- Christmas bells

Listen to how the sleigh bells and horse sounds come and go (Intermittent) while the snow provides a constant backdrop (Background).

### Tavern
Medieval inn atmosphere with:
- Crackling fireplace (Background)
- Pub background chatter (Background)
- Lute music - Greensleeves (in a group, so songs don't overlap)
- Clinking glasses and dishes (Intermittent)
- Occasional door sounds (Intermittent)

Notice how the lute plays periodically without overlapping with itself, creating the feel of a bard performing between songs.

---

## Audio Quality Tips

### Sample Rates
- Use consistent sample rates (44.1kHz or 48kHz)
- Mixing different sample rates works but may affect quality

### Bitrates
- Higher bitrates (192kbps+) sound better but use more bandwidth
- 128kbps is acceptable for most ambient sounds
- Consider your network and speaker quality

### Volume Normalization
- Normalize your files to similar volume levels before importing
- This makes it easier to balance the mix in Sonorium
- If one track is much louder than others, reduce it in an audio editor first

### File Lengths
| Length | Typical Use | Notes |
|--------|-------------|-------|
| **1+ minutes** | Background ambience | Great for base layers; longer feels less repetitive |
| **15-60 seconds** | Background, Ebb & Flow or Intermittent | Medium-length sounds work well in any mode |
| **Under 15 seconds** | Accent sounds | Auto plays these as Intermittent to avoid annoying repetition |

---

## Creating Realistic Ambience

### Variation is Key

The difference between "ambient sound" and "annoying loop" is variation. Real environments change constantly:
- Rain intensity fluctuates
- Wind comes in gusts
- Birds don't sing continuously
- Traffic ebbs and flows

Use Ebb & Flow and varied Interval values to recreate this natural variation.

### Avoid Common Mistakes

**Mistake: Everything at 100% Interval**
- Result: Every sound plays constantly—overwhelming and artificial
- Fix: Reserve 100% for 1-2 base layers. Use 30-70% for dynamic elements

**Mistake: Short sounds in Background mode**
- Result: A 3-second bird call repeating every 3 seconds
- Fix: Use Intermittent for short sounds, or increase the Short File Threshold

**Mistake: Multiple similar sounds playing together**
- Result: Three different lute songs overlapping, sounding like chaos
- Fix: Put similar featured sounds in a group so only one plays at a time

**Mistake: A looping recording that fades in and out on its own**
- Result: The theme goes quiet each time the file loops
- Fix: Put it in a Merry-go-round group with a Crossfade at least as long as the file's fade

---

## Troubleshooting

### Theme Not Appearing
- If created via UI, verify it appears in the Themes list and refresh the page
- If created via file system, ensure the folder is in `/media/sonorium/` and click **Refresh**
- Verify files are supported formats (MP3, WAV, FLAC, OGG)
- Check addon logs for errors

### Theme Has No Tracks
- Upload audio files using the upload area at the bottom of the Theme Editor
- If using file system, verify the folder contains playable audio files
- Check file extensions are correct (case-sensitive on some systems)

### Settings Not Saving
- In the Theme Editor, changes are kept only after **Save Theme**; **Cancel** reverts them
- Ensure the addon has write access to the media folder
- Check addon logs for permission errors
- Try refreshing the page and making the change again
