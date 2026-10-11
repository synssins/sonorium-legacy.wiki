# Getting Started

This guide will help you install Sonorium and play your first ambient soundscape.

## What is Sonorium?

Sonorium is a Home Assistant addon (also available for Docker and as a Windows app) that creates immersive ambient audio environments. Instead of playing a single audio file on repeat, Sonorium blends multiple sounds together and varies them over time—creating soundscapes that feel alive and natural.

**Examples of what you can create:**
- A rainstorm where thunder rumbles occasionally and rain intensity changes
- A forest where bird songs fade in and out like a real dawn chorus
- A coffee shop where conversations drift in and out of earshot
- A medieval tavern with crackling fire and occasional lute music

## Installation

### One-Click Install (Recommended)

Click the button below to add the Sonorium repository to your Home Assistant:

[![Add Repository](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsynssins%2Fsonorium)

Sonorium needs the **Mosquitto broker** add-on (Settings → Add-ons → Add-on Store), started with **Start on boot** on.

Then:
1. Go to **Settings** → **Add-ons** → **Add-on Store**
2. Find "Sonorium" and click **Install**
3. Click **Start**
4. Click **Open Web UI** (or find Sonorium in your sidebar)

### Manual Installation

1. In Home Assistant, go to **Settings** → **Add-ons** → **Add-on Store**
2. Click the three dots (⋮) in the top right → **Repositories**
3. Add: `https://github.com/synssins/sonorium`
4. Click **Add** → **Close**
5. Refresh the page, find "Sonorium", and click **Install**

## First Run

When you first start Sonorium, three starter themes are installed:
- **Sleigh Ride** - Winter ambience with sleigh bells and horses
- **Tavern** - Medieval inn with fireplace and pub atmosphere
- **A Rainy Day... Or is it?**

### Playing Your First Theme

1. Open Sonorium from your Home Assistant sidebar
2. Click **Settings** in the left menu
3. Select **Speakers**
4. Enable the speakers you want to use with Sonorium
5. Click **Channels** in the menu
6. Click **New Channel**
7. Pick a theme, for example "Tavern" or "Sleigh Ride"
8. Pick speakers by floor, area or one at a time, and save
9. Click the **Play** button on the channel's card

You should hear ambient audio playing through your selected speakers!

### The Channels Page

![Channels](https://raw.githubusercontent.com/synssins/sonorium/main/screenshots/Channels.png)

Every channel is a block of the same size: its theme's icon, name and speakers at the top, with Edit (✎) and ⋯ (Delete and more).

- **Theme or playlist:** the two buttons right of the fields. The palette plays a theme (Theme and Preset); the playlist icon plays a playlist (Playlist and Playing).
- **Now and Next:** the line under the fields shows the sequence step or playlist entry playing and when the next one starts. **Next** skips ahead.
- **Speaker button:** left of the Volume slider. Mutes the speakers: the sound sent to them goes silent, on any kind of speaker. It turns red while muted.
- **Headphones button:** plays the channel on the device you're using, with its own volume slider, even while the speakers are stopped. Start on headphones, add speakers, then press Play: the speakers join the same stream without a break.
- **Play / Stop:** starts or stops the channel on its speakers. Stop is red. Stop stops the speakers only.
- **Recent changes:** the channel's latest changes with their times: started, stopped, muted, theme, preset, sequence step, playlist entry.

Channels fade in when they start and fade out when they stop.

### Understanding What You Hear

When playing the Tavern theme, notice:
- The fireplace and pub chatter play all the time (Background)
- The lute songs are in a group, so they take turns and never overlap
- Glass clinking and door sounds appear now and then (Intermittent)

This variation is what makes Sonorium different from a simple audio loop.

## Adding Your Own Audio

### Creating a Theme in the UI

1. Go to the **Themes** page
2. Click **Create theme**
3. Enter a name for your theme (for example "Rain Storm")
4. The new theme opens in the Theme Editor
5. Add a description and categories at the top if you want them

### Adding Audio Files to a Theme

1. Open the theme in the Theme Editor
2. Use the upload button above the track list
3. Select one or more audio files (MP3, WAV, FLAC, or OGG)
4. Files upload and land in **Unassigned**. Nothing there plays yet
5. Pick each file's Mode, or drag it into a section: **Background**, **Intermittent** or **Ebb & Flow**
6. Adjust each track's volume and its Interval or Duration
7. Click **Save Theme**

All files in a theme can play together, blending into a single soundscape. A file added while the theme is playing joins the mix at once.

### Groups

- **Groups:** a group belongs to its section and plays that section's way: Background groups are Merry-go-round, Intermittent groups take turns, Ebb & Flow groups play every file at once. Make one with the section's New group.

Then drag tracks onto it. See [Track Settings](Track-Settings#groups) for details, and [Themes](Themes#files-from-another-theme) for adding files from another theme.

### Alternative: File System Access

You can also add themes directly via the file system at `/media/sonorium/`:

```
/media/sonorium/
├── Rain Storm/
│   ├── rain_heavy.mp3
│   ├── thunder_distant.mp3
│   └── wind_howling.mp3
└── Forest/
    ├── birds_morning.mp3
    └── stream.mp3
```

After adding folders manually, click **Refresh** on the Themes page to detect them.

## Configuration

### Stream URL

The default is `auto`: Sonorium finds the address speakers use to reach it. If a speaker can't connect, set it by hand:

1. Go to **Settings** → **Add-ons** → **Sonorium** → **Configuration**
2. Set `sonorium__stream_url` to `http://YOUR_HA_IP:8008`, for example `http://192.168.1.100:8008`
3. Save and restart the add-on

### Other Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `sonorium__stream_url` | `auto` | Address speakers use to reach Sonorium; set your IP address if a speaker can't connect |
| `sonorium__path_audio` | `/media/sonorium` | Where theme folders are stored |
| `sonorium__max_channels` | `6` | Maximum simultaneous audio channels |

## Understanding Playback Modes

Each track has a **mode** and a **volume**; the rest depends on its section. Tracks sit in sections by how they play:

- **Background:** plays all the time, looping smoothly. Rain, wind, a fire.
- **Intermittent:** plays once, then goes quiet before playing again. *Interval* sets the wait. In a group, the group decides when it plays. Bird calls, a thunder crack, a door.
- **Ebb & Flow:** always heard, but never at one level: it rises and falls between the two knobs of its Volume slider, gliding from one level to the next, never the same way twice. *Duration* sets how long each rise and fall takes, from shorter to longer. Wind, surf, rain that gusts.
- **Unassigned:** uploads and files added from another theme start here. Nothing here plays. Pick each file's Mode, or drag it into a section or a group.

### Why This Matters

A single rain recording playing on repeat sounds artificial. Real rain varies in intensity.

With Sonorium:
- Set steady rain to **Background** as a base layer
- Set heavy rain to **Ebb & Flow**: it swells and eases off like real downpours
- Put thunder cracks in a group so they take turns, with a gap of a few minutes

The result: A rainstorm that breathes and changes, feeling like weather rather than a loop.

See [Track Settings](Track-Settings) for detailed explanations and examples.

## Mobile Access

Sonorium works on phones and tablets:
- A top bar with the menu button is always there
- The menu opens downward and closes when you pick a page or tap the button again
- Cards fill the screen width and nothing scrolls sideways
- The **?** in the top bar explains the page you're on

## Next Steps

- Learn about [Track Settings](Track-Settings) to customize how each sound plays
- Create [Presets](Presets) to save your favorite configurations
- Let a channel change over time with [Sequences and Playlists](Sequences-and-Playlists)
- Set up [Speaker Groups](Speakers) for multi-room audio
- Check out the [Themes](Themes) guide for organization and building tips

## Quick Tips

- **Single-file themes work great!** A folder with just `rain.mp3` will loop with smooth crossfading
- **Use Ebb & Flow for variation**: sounds that rise and fall feel more natural
- **Listen before you play**: the headphones button on a channel plays it on your device
- **Star your favorites** for quick access from the Themes page
- **Presets travel with themes**—they're included when you export
- **Gapless means no crossfade**: only use it for audio files specifically designed to loop perfectly
