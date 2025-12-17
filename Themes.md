# Themes

A theme is a collection of audio files that play together to create an ambient soundscape. This guide covers how to organize, customize, and share themes.

## Theme Basics

### What is a Theme?

A theme is a folder containing audio files that blend together to create an environment. When you play a theme:
- All audio files can play simultaneously (based on their settings)
- Each file either loops continuously or plays intermittently
- You hear a layered soundscape that feels alive and dynamic

**Think of it like this:** A "Rainstorm" theme might contain separate recordings for rain, thunder, wind, and distant traffic. Sonorium mixes these together so you hear a realistic storm—not just a single rain recording on repeat.

### Creating a Theme

1. Go to the **Themes** page
2. Click **+ Category** to organize themes (optional) or **New Theme** directly
3. Enter a name (e.g., "Rainy Day", "Forest Morning", "Coffee Shop")
4. Optionally add a description, icon, and categories
5. Click **Create**

Your new theme appears in the list ready for you to add audio.

### Adding Audio Files

1. Click **Edit** on your theme (pencil icon)
2. In the Track Mixer section, click **Upload Tracks**
3. Select audio files from your computer
4. Files upload automatically and appear in the track list

**Supported formats:** MP3, WAV, FLAC, OGG

### Single-File Themes

A theme with just one audio file works great! Sonorium loops it with smooth crossfade blending—perfect for continuous sounds like rain, white noise, or ambient music.

---

## Building Great Themes

### The Layer Approach

The best themes combine different types of sounds:

| Layer Type | Description | Examples | Typical Settings |
|------------|-------------|----------|------------------|
| **Base Layer** | Constant background that establishes the space | Room tone, steady rain, ocean waves, crowd murmur | Continuous, 100% presence |
| **Dynamic Layer** | Sounds that come and go naturally | Wind gusts, bird chorus, traffic ebb | Presence mode, 40-70% presence |
| **Accent Layer** | Brief sounds that add interest | Thunder claps, bird calls, door sounds | Sparse mode, 10-40% presence |
| **Feature Layer** | Optional standout elements | Music, voices, distinctive sounds | Varies—often Exclusive |

### Example: Building a Forest Theme

**Base layers (always playing):**
- `forest_ambience.mp3` - General background hum of forest
- `stream_flowing.mp3` - Nearby water sounds

**Dynamic layers (fade in and out):**
- `bird_chorus.mp3` - Birds singing, fades in and out naturally (Presence mode, 60%)
- `wind_leaves.mp3` - Wind through trees, comes and goes (Presence mode, 50%)

**Accent layers (occasional):**
- `owl_call.mp3` - Distant owl (Sparse mode, 20%)
- `woodpecker.mp3` - Woodpecker tapping (Sparse mode, 25%)
- `branch_crack.mp3` - Twig snapping (Sparse mode, 15%)

**Result:** The forest feels alive. Bird songs swell and fade like real dawn chorus. Wind moves through periodically. Occasional owl calls and branch sounds add surprise without becoming repetitive.

---

## Organizing Themes

### Favorites

Star themes you use frequently:
1. Go to **Themes**
2. Click the star icon on any theme
3. Favorites appear at the top of the list

### Categories

Group related themes together:
1. Click **+ Category** on the Themes page to create categories like "Nature", "Weather", "Urban", "Fantasy"
2. When editing a theme, assign it to categories
3. Filter by category to find themes quickly

### Icons

Add visual identification with emoji icons:
1. Edit a theme
2. Click the icon field
3. Enter an emoji: 🌧️ ⚡ 🌲 🏰 ☕ 🌊

---

## Theme Metadata

Each theme has a `metadata.json` file that stores:
- Theme name and description
- Icon and categories
- Favorite status
- Track settings (volume, presence, playback modes)
- Presets

This file is created automatically when you first edit a theme.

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
1. Edit the theme
2. Click **Export Theme**
3. A zip file downloads containing all audio files and settings

The export includes:
- All audio files
- metadata.json (settings, presets, categories)
- Any custom files in the theme folder

### Importing a Theme

Add a theme from a zip file:
1. Go to **Themes**
2. Click **Import Theme**
3. Select a theme zip file
4. The theme is extracted and appears in your library

Imported themes get a new UUID to avoid conflicts with existing themes.

---

## Bundled Starter Themes

Sonorium includes two themes to get you started:

### Sleigh Ride
Winter ambience featuring:
- Sleigh bells and jingles
- Horse-drawn carriage sounds
- Gentle snowfall
- Christmas bells

Listen to how the sleigh bells and horse sounds appear intermittently (Sparse mode) while the snow provides a constant backdrop (Continuous mode).

### Tavern
Medieval inn atmosphere with:
- Crackling fireplace (Continuous)
- Pub background chatter (Continuous)
- Lute music - Greensleeves (Exclusive, so songs don't overlap)
- Clinking glasses and dishes (Sparse)
- Occasional door sounds (Sparse)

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
| **1+ minutes** | Continuous ambience | Great for base layers—longer feels less repetitive |
| **15-60 seconds** | Either continuous or sparse | Medium-length sounds work well in any mode |
| **Under 15 seconds** | Accent sounds | Auto mode treats these as sparse to avoid annoying repetition |

---

## Creating Realistic Ambience

### Variation is Key

The difference between "ambient sound" and "annoying loop" is variation. Real environments change constantly:
- Rain intensity fluctuates
- Wind comes in gusts
- Birds don't sing continuously
- Traffic ebbs and flows

Use Presence mode and varied presence percentages to recreate this natural variation.

### Avoid Common Mistakes

**Mistake: Everything at 100% presence**
- Result: Every sound plays constantly—overwhelming and artificial
- Fix: Reserve 100% for 1-2 base layers. Use 30-70% for dynamic elements

**Mistake: Short sounds in Continuous mode**
- Result: A 3-second bird call repeating every 3 seconds
- Fix: Use Sparse mode for short sounds, or increase the Short File Threshold

**Mistake: Multiple similar sounds playing together**
- Result: Three different lute songs overlapping, sounding like chaos
- Fix: Mark similar featured sounds as Exclusive so only one plays at a time

---

## Troubleshooting

### Theme Not Appearing
- If created via UI, verify it appears in the Themes list and refresh the page
- If created via file system, ensure the folder is in `/media/sonorium/` and click **Refresh**
- Verify files are supported formats (MP3, WAV, FLAC, OGG)
- Check addon logs for errors

### Theme Has No Tracks
- Upload audio files using the **Upload Tracks** button in the theme editor
- If using file system, verify the folder contains playable audio files
- Check file extensions are correct (case-sensitive on some systems)

### Settings Not Saving
- Settings save automatically when you make changes in the UI
- Ensure the addon has write access to the media folder
- Check addon logs for permission errors
- Try refreshing the page and making the change again
