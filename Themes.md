# Themes

A theme is a collection of audio files that play together to create an ambient soundscape. This guide covers how to organize, customize, and share themes.

## Theme Basics

### What is a Theme?

A theme is a folder containing audio files that blend together to create an environment. When you play a theme:
- All audio files can play simultaneously (based on their settings)
- Each file plays in its section's mode: Background, Intermittent or Ebb & Flow (files in Unassigned don't play)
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
2. Use the upload button above the track list
3. Select audio files from your computer
4. Files upload and land in **Unassigned**. Pick each file's Mode, or drag it into a section or a group

A file added while the theme is playing joins the mix at once. A removed file leaves the mix. Nothing restarts.

### The Theme Editor

![Edit Theme](https://raw.githubusercontent.com/synssins/sonorium/main/screenshots/Theme_Editor.png)

- **Top:** name, categories and description.
- **Tracks:** in sections by how they play: **Unassigned**, **Background**, **Intermittent** and **Ebb & Flow**. Every section is always shown, even empty, with its own column headings and its own **New group**.
- **Above the list:** **Sequences**, **Preview mix**, upload, **Add from another theme** and **Reset all**.
- **Bottom:** the preset field, and the save buttons.
- **Live changes:** what you change is heard on speakers playing the theme while you edit. **Cancel** reverts unsaved changes; **Save Theme** keeps them and closes.
- **Preview mix** plays the whole theme on the device you're editing from, without touching the speakers.
- **Revert changes** puts settings back as they were when Save was last pressed.
- **?** explains sections, modes, groups, sequences and saving.

### Sections

These are the same words as the **?** help in the Theme Editor.

- **Sections:** tracks sit in sections by how they play: Background, Intermittent and Ebb & Flow. Every section is always there, even empty. Change a track's Mode, or drag it to another section or into a group in one, and it moves there and plays that way. A track in a group plays its group's way: drag it out to change it.
- **Unassigned:** uploads and files added from another theme start here. Nothing here plays. Pick each file's Mode, or drag it into a section or a group.
- **Groups:** a group belongs to its section and plays that section's way: Background groups are Merry-go-round, Intermittent groups take turns, Ebb & Flow groups play every file at once. Make one with the section's New group.
- **Files from another theme:** a linked file goes anywhere your own files can. A preset that turns one on shows ⚭.

See [Track Settings](Track-Settings) for the modes and every setting.

### Groups

A group is a folder inside the theme. It belongs to its section and plays that section's way:

- **Background groups are Merry-go-round:** one file plays, then crossfades into another picked at random, never the same one twice in a row. Crossfade sets the overlap. One file crossfades into itself. Use 3 or more files of the same scene for a bed that never repeats the same way.
- **Intermittent groups take turns:** only one plays at a time, never overlapping, with a random gap between them. Use it for sounds that shouldn't pile up, like thunder cracks or songs from one musician.
- **Ebb & Flow groups play every file at once:** each rising and falling on its own. With the group's Pause between plays on, the files pause at staggered times and at least one is always playing.

Make a group with the section's **New group**, then drag tracks onto it or use a track's ⋯ menu. **Deleting a group** keeps its files; they move back into its section. On disk, a group is a subfolder of the theme folder. See [Track Settings](Track-Settings#groups) for more.

**Recordings that fade in and out on their own:** played as a plain loop, the theme goes quiet each time the file fades out. Put the file in a Background group (Merry-go-round) and set the Crossfade at least as long as the file's fade. The next file (or the same one again) is already playing while this one fades.

### Files from Another Theme

A theme can use files **linked** from other themes without copying them, like rain over a campsite or a storm over a tavern.

- **Linked file:** plays here but stays in its own theme. Add one with Add from another theme above the list; it starts in Unassigned. If the file is gone, it shows Missing.
- **Presets:** turn linked files on and other tracks off, like rain that mutes the crickets. A preset that turns a linked file on shows ⚭.

**Add files from another theme:**

1. Click **Add from another theme** above the track list.
2. Pick a theme. Its files are listed with a preview button and a checkbox.
3. Tick the files you want and click **Add**.
4. They start in **Unassigned**, muted. Pick each file's Mode, or drag it into a section or a group.

Make a preset that turns them on (and turns off what they replace), then click **Save Theme**.

**Example: rain over a campsite.** Your "Campsite" theme has crickets, a fire and an owl. Link the rain from your "Rainy Day" theme and put it in Background. Make a preset called "Rain" that turns the rain on and mutes the crickets. With the default preset you hear the campsite. Switch to "Rain" and the rain fades in while the crickets fade out.

**Good to know:**

- A linked file plays from its own theme's folder. Nothing is copied, and the other theme is never changed.
- If the other theme or the file is gone, the track shows **Missing** and doesn't play. Its settings are kept.
- **Remove link** in the track's ⋯ menu removes the file from this theme. The file in the other theme stays.
- Exporting a theme copies its linked files into the zip, so a shared theme is complete.
- Intrusion groups are retired in 1.7.0. Their linked files became ordinary files of the theme.

### Sequences

A theme can have sequences: some of its presets in the order you choose, gliding from one to the next. Open **Sequences** above the track list. See [Sequences and Playlists](Sequences-and-Playlists).

**Supported formats:** MP3, WAV, FLAC, OGG

### Single-File Themes

A theme with just one audio file works great! Sonorium loops it with smooth crossfade blending—perfect for continuous sounds like rain, white noise, or ambient music.

---

## Building Great Themes

### The Layer Approach

The best themes combine different types of sounds:

| Layer Type | Description | Examples | Typical Settings |
|------------|-------------|----------|------------------|
| **Base Layer** | Constant background that establishes the space | Room tone, steady rain, ocean waves, crowd murmur | Background |
| **Dynamic Layer** | Sounds that rise and fall | Wind gusts, bird chorus, surf | Ebb & Flow, with Duration and Rise to taste |
| **Accent Layer** | Brief sounds that add interest | Thunder claps, bird calls, door sounds | Intermittent, 10-40% Interval |
| **Feature Layer** | Optional standout elements | Music, voices, distinctive sounds | Often a group, so they take turns |

### Example: Building a Forest Theme

**Base layers (always playing):**
- `forest_ambience.mp3` - General background hum of forest
- `stream_flowing.mp3` - Nearby water sounds

**Dynamic layers (rise and fall):**
- `bird_chorus.mp3` - Birds singing, swelling and fading (Ebb & Flow)
- `wind_leaves.mp3` - Wind through trees, in gusts (Ebb & Flow, Rise toward Sudden)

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
- Track and group settings (mode, volume, interval or duration, fades)

Presets and sequences are kept next to it in `presets.json`. Both files follow the theme's files: a new file gets an entry with the default settings, and entries for removed files and group folders are deleted. Themes from before 1.5.0 are converted the first time 1.5.0 starts; the old file is kept as `metadata.json.pre-presets.bak`. The first time 1.7.0 starts, Auto tracks and Intrusion groups are retired and Ebb & Flow's Interval becomes Duration; each theme keeps backups of its old settings files (`*.pre-auto.bak`, `*.pre-links.bak`, `*.pre-duration.bak`).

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
- metadata.json and presets.json (settings, presets, sequences, categories)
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
| **Under 15 seconds** | Accent sounds | Usually best as Intermittent, to avoid annoying repetition |

---

## Creating Realistic Ambience

### Variation is Key

The difference between "ambient sound" and "annoying loop" is variation. Real environments change constantly:
- Rain intensity fluctuates
- Wind comes in gusts
- Birds don't sing continuously
- Traffic ebbs and flows

Use Ebb & Flow, Intermittent and groups to recreate this natural variation.

### Avoid Common Mistakes

**Mistake: Everything in Background**
- Result: Every sound plays constantly—overwhelming and artificial
- Fix: Keep Background for 1-2 base layers. Use Ebb & Flow and Intermittent for the rest

**Mistake: Short sounds in Background mode**
- Result: A 3-second bird call repeating every 3 seconds
- Fix: Use Intermittent for short sounds

**Mistake: Multiple similar sounds playing together**
- Result: Three different lute songs overlapping, sounding like chaos
- Fix: Put similar featured sounds in an Intermittent group so only one plays at a time

**Mistake: A looping recording that fades in and out on its own**
- Result: The theme goes quiet each time the file loops
- Fix: Put it in a Background group (Merry-go-round) with a Crossfade at least as long as the file's fade

---

## Troubleshooting

### Theme Not Appearing
- If created via UI, verify it appears in the Themes list and refresh the page
- If created via file system, ensure the folder is in `/media/sonorium/` and click **Refresh**
- Verify files are supported formats (MP3, WAV, FLAC, OGG)
- Check addon logs for errors

### Theme Has No Tracks
- Upload audio files using the upload button above the track list
- Tracks in **Unassigned** don't play: pick a Mode or drag them into a section
- If using file system, verify the folder contains playable audio files
- Check file extensions are correct (case-sensitive on some systems)

### Settings Not Saving
- In the Theme Editor, changes are kept only after **Save Theme**; **Cancel** reverts them
- Ensure the addon has write access to the media folder
- Check addon logs for permission errors
- Try refreshing the page and making the change again
