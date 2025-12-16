# Getting Started

This guide will help you install Sonorium and play your first ambient soundscape.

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

When you first start Sonorium, two starter themes are automatically installed:
- **Sleigh Ride** - Winter ambience with sleigh bells and horses
- **Tavern** - Medieval inn with fireplace and pub atmosphere

### Playing Your First Theme

1. Open Sonorium from your Home Assistant sidebar
2. Click **Settings** on the left. 
3. Select **Speakers** on the left.
4. Choose the speakers you want visible to Sonorium. 
5. Click **Channels** on the top left.
6. You'll see the **Channels** view with an empty channel
7. Click **Select Theme** and choose "Tavern" or "Sleigh Ride"
8. Click **Select Speakers** and pick one or more speakers
9. Click the **Play** button

You should hear ambient audio playing through your selected speakers!

## Adding Your Own Audio

### Creating a Theme in the UI

1. Go to the **Themes** page
2. Click **New Theme**
3. Enter a name for your theme (e.g., "Rain Storm")
4. Optionally add a description, icon, and categories
5. Click **Create**
6. Your new theme appears in the list—click **Edit** to add tracks

### Adding Audio Files to a Theme

1. Edit the theme (click the pencil icon)
2. In the Track Mixer section, click **Upload Tracks**
3. Select one or more audio files (MP3, WAV, FLAC, or OGG)
4. Files upload and appear in the track list
5. Adjust track settings as desired

All files in a theme play together, blending into a single soundscape.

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

### Stream URL (Important!)

By default, Sonorium uses `http://homeassistant.local:8008` for streaming. Many speakers (Google Cast, Sonos) cannot resolve this hostname.

**Fix:** Change the stream URL to your Home Assistant's IP address:

1. Go to **Settings** → **Add-ons** → **Sonorium** → **Configuration**
2. Change `sonorium__stream_url` to `http://YOUR_HA_IP:8008`
   - Example: `http://192.168.1.100:8008`
3. Restart the addon

### Other Settings

| Setting | Default | Description |
|---------|---------|-------------|
| `sonorium__stream_url` | `http://homeassistant.local:8008` | Base URL for audio streams |
| `sonorium__path_audio` | `/media/sonorium` | Where theme folders are stored |
| `sonorium__max_channels` | `6` | Maximum simultaneous channels |

## Next Steps

- Learn about [Track Settings](Track-Settings) to customize your themes
- Create [Presets](Presets) to save your favorite configurations
- Set up [Speaker Groups](Speakers) for multi-room audio
- Check out the [Themes](Themes) guide for organization tips

## Quick Tips

- **Single-file themes work great!** A folder with just `rain.mp3` will loop seamlessly
- **Use the Track Mixer** to adjust how prominent each sound is in the mix
- **Star your favorites** for quick access from the Themes page
- **Presets are portable** - they travel with the theme if you export it
