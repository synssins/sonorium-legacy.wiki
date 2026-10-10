# Getting Started

This guide will help you install Sonorium and play your first ambient soundscape.

## What is Sonorium?

Sonorium is a Home Assistant addon that creates immersive ambient audio environments. Instead of playing a single audio file on repeat, Sonorium blends multiple sounds together and varies them over time—creating soundscapes that feel alive and natural.

**Examples of what you can create:**
- A rainstorm where thunder rumbles occasionally and rain intensity changes
- A forest where bird songs fade in and out like a real dawn chorus
- A coffee shop where conversations drift in and out of earshot
- A medieval tavern with crackling fire and occasional lute music

## Installation

### One-Click Install (Recommended)

Click the button below to add the Sonorium repository to your Home Assistant:

[![Add Repository](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsynssins%2Fsonorium)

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
5. Click **Channels** at the top left
6. You'll see the Channels view with an empty channel
7. Click **Select Theme** and choose "Tavern" or "Sleigh Ride"
8. Click **Select Speakers** and pick one or more speakers
9. Click the **Play** button

You should hear ambient audio playing through your selected speakers!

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
2. Use the upload area at the bottom of the editor
3. Select one or more audio files (MP3, WAV, FLAC, or OGG)
4. Files upload and appear in the track table
5. Adjust each track's mode, volume and interval
6. Click **Save Theme**

All files in a theme can play together, blending into a single soundscape. A file added while the theme is playing joins the mix at once.

### Groups

A group is a folder inside the theme. Each group has a **Mode**, picked in the group's row in the Theme Editor:

- **Group mode:** Intermittent plays one track at a time with a gap; Merry-go-round makes a continuous bed.
- **Intermittent group:** on its turn, a track plays its whole file once, start to finish, then hands over. Background and Ebb & Flow are for the ambience outside groups.
- **Merry-go-round:** one file plays, then crossfades into another picked at random, never the same one twice in a row. Crossfade sets the overlap. One file crossfades into itself. Use 3 or more files of the same scene for a bed that never repeats the same way.
- **Intrusion group:** a group in Intrusion mode, marked 🔗. Its tracks keep their own mode and settings, and it can hold files linked from other themes.

Add one with **New group** in the Theme Editor, then drag tracks onto it. See [Track Settings](Track-Settings#groups) for details, and [Themes](Themes#intrusions) for adding files from another theme.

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

Each track has a **mode**, a **volume** and an **interval**. There are four modes:

- **Background:** plays all the time, looping smoothly. Rain, wind, a fire.
- **Intermittent:** plays once, then goes quiet before playing again. *Interval* sets the wait. In a group, the group decides when it plays. Bird calls, a thunder crack, a door.
- **Ebb & Flow:** fades in, plays a while, fades out, then stays quiet before coming back. *Interval* sets how much of the time it's heard. Distant traffic, a passing crowd.
- **Auto:** picks for you. Under 15 seconds plays Intermittent, longer plays Ebb & Flow. At 100% *interval*, either plays as Background.

### Why This Matters

A single rain recording playing on repeat sounds artificial. Real rain varies in intensity.

With Sonorium:
- Set steady rain to **Background** as a base layer
- Set heavy rain bursts to **Ebb & Flow at 40% Interval**: they fade in and out like real downpours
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
- Set up [Speaker Groups](Speakers) for multi-room audio
- Check out the [Themes](Themes) guide for organization and building tips

## Quick Tips

- **Single-file themes work great!** A folder with just `rain.mp3` will loop with smooth crossfading
- **Use Ebb & Flow for variation**: sounds that fade in and out feel more natural
- **Star your favorites** for quick access from the Themes page
- **Presets travel with themes**—they're included when you export
- **Gapless means no crossfade**: only use it for audio files specifically designed to loop perfectly
