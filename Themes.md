# Themes

A theme is a collection of audio files that play together to create an ambient soundscape. This guide covers how to organize, customize, and share themes.

## Theme Basics

### What is a Theme?

A theme is a collection of audio files that blend together. When you play a theme:
- All audio files play simultaneously
- Each file loops (with crossfade or sparse playback)
- You hear a layered soundscape, not individual tracks

### Creating a Theme

1. Go to the **Themes** page
2. Click **New Theme**
3. Enter a name (e.g., "Rainy Day")
4. Optionally add a description, icon, and categories
5. Click **Create**

Your new theme appears in the list ready for you to add audio.

### Adding Audio Files

1. Click **Edit** on your theme (pencil icon)
2. In the Track Mixer section, click **Upload Tracks**
3. Select audio files from your computer (MP3, WAV, FLAC, OGG)
4. Files upload automatically and appear in the track list

### Single-File Themes

A theme with just one audio file works great! Sonorium loops it seamlessly with crossfade blending—perfect for continuous sounds like rain or white noise.

---

## Organizing Themes

### Favorites

Star themes you use frequently:
1. Go to **Themes**
2. Click the star icon on any theme
3. Favorites appear at the top of the list

### Categories

Group related themes together:
1. Edit a theme
2. Add categories like "Nature", "Weather", "Urban", "Fantasy"
3. Filter by category on the Themes page

### Icons

Add visual flair with emoji icons:
1. Edit a theme
2. Click the icon field
3. Enter an emoji (🌧️ ⚡ 🌲 🏰)

---

## Theme Metadata

Each theme has a `metadata.json` file that stores:
- Theme name and description
- Icon and categories
- Favorite status
- Track settings (volume, presence, modes)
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

## Bundled Themes

Sonorium includes two starter themes:

### Sleigh Ride
Winter ambience featuring:
- Sleigh bells and jingles
- Horse-drawn carriage sounds
- Gentle snowfall
- Christmas bells

### Tavern
Medieval inn atmosphere with:
- Crackling fireplace
- Pub background chatter
- Lute music (Greensleeves)
- Clinking glasses and dishes
- Occasional door sounds

These themes demonstrate how to combine continuous ambience with sparse accent sounds.

---

## Theme Tips

### Audio Quality
- Use consistent sample rates (44.1kHz or 48kHz)
- Higher bitrates (192kbps+) sound better but use more bandwidth
- Normalize your files to similar volume levels before importing

### File Lengths
- **Long files (1+ minutes):** Great for continuous ambience
- **Short files (<15 seconds):** Automatically use sparse playback
- **Medium files:** Work well for either continuous or sparse

### Layering Sounds
A good theme typically has:
- **1-2 base layers:** Continuous background (rain, wind, room tone)
- **2-4 accent layers:** Occasional sounds (thunder, birds, creaks)
- **0-1 feature layers:** Optional standout sounds (music, voices)

### Avoiding Repetition
- Use the Presence setting to vary how often sounds play
- Mark short sounds as Sparse mode
- Add multiple variations of the same sound type (thunder1.mp3, thunder2.mp3)
- Longer files naturally feel less repetitive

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
- Check file extensions are correct

### Settings Not Saving
- Settings save automatically when you make changes in the UI
- Ensure the addon has write access to the media folder
- Check addon logs for permission errors
