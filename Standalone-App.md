# Standalone Windows App

Sonorium is also available as a standalone Windows application that runs without Home Assistant. This guide covers installation, features, architecture, and the automatic update system.

**Current Version: 0.2.26**

## Overview

The standalone app provides the same ambient soundscape mixing capabilities as the Home Assistant addon, but runs directly on Windows. It's perfect for:
- Users who don't have Home Assistant
- Desktop ambient sound while working
- Testing themes before deploying to HA
- Portable use on laptops

## Installation

### Download

1. Go to the [Releases page](https://github.com/synssins/sonorium/releases)
2. Download `Sonorium.exe` from the latest release
3. Place it anywhere you'd like (e.g., `C:\Sonorium\` or your Desktop)
4. Double-click to run

No installation required—it's a single portable executable.

### First Run

On first launch:
1. Windows may show a SmartScreen warning (click "More info" → "Run anyway")
2. The app creates folders next to the executable:
   - `config/` - Settings and saved channels
   - `themes/` - Your ambient soundscapes
   - `logs/` - Application logs
3. A web browser opens to the Sonorium interface at `http://localhost:8008`
4. Bundled themes (Sleigh Ride, Tavern) are automatically installed

## Features

The standalone app includes:
- All theme mixing features (playback modes, interval, volume, presets)
- Local speaker output (plays through your default audio device)
- Network speaker streaming (DLNA devices on your network)
- Channel-based multi-channel playback
- Theme import/export
- Plugin system

### Differences from HA Addon

| Feature | Standalone App | HA Addon |
|---------|---------------|----------|
| Speaker discovery | DLNA/SSDP network scan | Home Assistant media_players |
| Local playback | Yes (default audio device) | No |
| Multi-zone | Via network speakers + channels | Via HA speakers + channels |
| Configuration | Local config file | HA addon settings |
| Updates | Automatic self-update | HA addon store |

---

## Architecture

The standalone app uses a channel-based streaming architecture that supports both local and network playback.

### Audio Pipeline

```
Audio Files → Theme → ThemeStream (mixing) → Channel → Output
                                                ↓
                                    ┌──────────┴──────────┐
                                    ↓                     ↓
                              Local Output          Network Stream
                           (Direct PCM)           (HTTP MP3 Stream)
```

### Core Components

**ThemeStream**
- Loads all audio files from a theme folder
- Mixes tracks together in real-time with sqrt(n) normalization
- Applies per-track settings (volume, interval, playback mode)
- Outputs raw PCM audio chunks

**Channel**
- Persistent audio stream endpoint
- Manages theme playback with smooth crossfading when themes change
- Maintains a broadcast buffer for multiple clients
- Applies output gain for network streams

**Local Playback (LocalStreamPlayer)**
- Reads PCM directly from the channel's broadcast buffer
- Outputs to the system's default audio device via sounddevice
- Low-latency playback with no encoding overhead
- Single destination (the computer running Sonorium)

**Network Streaming (ChannelStream)**
- Encodes PCM to MP3 in real-time using PyAV
- Serves HTTP streams at `/stream/channel{n}`
- Supports DLNA/UPnP speakers discovered via SSDP
- Multiple speakers can connect to the same channel

### Channel Model

```
Session
├── Theme (what to play)
├── Speakers (where to play)
│   ├── local (direct PCM output)
│   └── network_speaker.{id} (HTTP stream)
├── Channel (assigned streaming channel)
└── Settings (volume, preset, etc.)
```

A channel represents one playback instance:
- Each channel is assigned to a channel when played
- Channels persist across theme changes (speakers don't reconnect)
- Multiple channels can run simultaneously on different channels
- Theme changes trigger smooth crossfades, not reconnections

### Network Speaker Discovery

The app uses SSDP (Simple Service Discovery Protocol) to find DLNA/UPnP speakers:

1. **Discovery**: Sends M-SEARCH multicast to 239.255.255.250:1900
2. **Response**: Speakers respond with their device description URL
3. **Parsing**: Fetches device XML to get name, capabilities, control URL
4. **Streaming**: Sends HTTP stream URL to speaker via UPnP AVTransport

Supported protocols:
- **DLNA** - Digital Living Network Alliance (most network speakers)
- **UPnP AV** - Universal Plug and Play Audio/Video
- **SSDP/mDNS** - For device discovery

**Not yet supported:**
- AirPlay / AirPlay 2 (Apple devices)
- Sonos native protocol
- Chromecast (requires additional implementation)

### Data Flow: Local vs Network

**Local Speaker:**
```
Channel Buffer (PCM) → LocalStreamPlayer → sounddevice → Audio Device
```
- Direct memory read, no encoding
- ~1024 samples per callback (~23ms)
- Volume applied in software

**Network Speaker:**
```
Channel Buffer (PCM) → ChannelStream → MP3 Encoder → HTTP Response → Speaker
```
- Real-time MP3 encoding (128kbps)
- Output gain applied (default 6x boost)
- HTTP streaming with chunked transfer

---

## Automatic Updates

The standalone app includes a built-in automatic update system that checks for new versions and can update itself without manual downloads.

### How Updates Work

1. **Automatic check**: On startup, the app checks GitHub releases for newer versions
2. **Notification**: If an update is available, a dialog appears showing:
   - New version number
   - Release notes (what's changed)
   - Download size
3. **Download**: Click "Download & Install" to download the update
4. **Install**: After download completes, click "Install" to apply the update
5. **Seamless restart**: The app restarts with the new version
6. **Playback recovery**: If music was playing, it automatically resumes after the update

### Update Dialog

When an update is available, you'll see:

```
┌─────────────────────────────────────────┐
│     Sonorium v0.3.0 Available           │
│     Current version: v0.2.26            │
│                                         │
│ What's new:                             │
│ • New feature X                         │
│ • Bug fix Y                             │
│ • Improvement Z                         │
│                                         │
│ Download size: 8.5 MB                   │
│                                         │
│ [Download & Install] [Later] [Skip]     │
└─────────────────────────────────────────┘
```

### Update Options

- **Download & Install**: Downloads the update and applies it immediately
- **Remind Later**: Dismisses the dialog; you'll be reminded next time
- **Skip This Version**: Won't notify you about this specific version again

### Manual Update Check

To check for updates manually:
1. Click the menu icon (☰) in the app
2. Select "Check for Updates"
3. The app will check and show results

### Playback Recovery

If you're playing ambient sound when an update is installed:
1. The app saves your current playback state (theme, preset, volume)
2. The update is applied
3. The app restarts
4. Playback automatically resumes where you left off

This ensures updates don't interrupt your ambient experience.

### Update Process Details

When you click "Download & Install":
1. The new `Sonorium.exe` is downloaded to a temporary location
2. A small `updater.exe` helper is launched
3. The main app closes
4. The updater:
   - Waits for the app to fully close
   - Backs up the current version
   - Replaces with the new version
   - Launches the updated app
5. If anything fails, the backup is restored

### Troubleshooting Updates

**Update check fails:**
- Check your internet connection
- GitHub may be temporarily unavailable
- Try again in a few minutes

**Download fails:**
- Check available disk space
- Firewall may be blocking the download
- Try downloading manually from the releases page

**Update doesn't apply:**
- The app needs write permission to its own folder
- Try running as Administrator, or move the app to a user-writable location
- Check that antivirus isn't blocking the updater

**App won't start after update:**
- The updater keeps a backup—find `Sonorium.exe.backup` in the app folder
- Rename it back to `Sonorium.exe` to restore the previous version
- Report the issue on GitHub

---

## Configuration

### Folder Structure

When you run Sonorium.exe, it creates these folders next to itself:

```
Sonorium/
├── Sonorium.exe          # The application
├── config/
│   └── config.json       # Settings, sessions, preferences
├── themes/
│   ├── Sleigh Ride/      # Bundled theme
│   ├── Tavern/           # Bundled theme
│   └── Your Theme/       # Your custom themes
├── logs/
│   ├── sonorium.log      # Application log
│   └── launcher_*.log    # Startup log
└── plugins/              # Custom plugins (optional)
```

### Config Location

Settings are stored in: `config/config.json` (next to the EXE)

If the app can't write next to the EXE (e.g., in Program Files), it falls back to:
- Windows: `%APPDATA%\Sonorium\`
- macOS: `~/Library/Application Support/Sonorium/`
- Linux: `~/.config/Sonorium/`

### Logs

Logs are stored in: `logs/` folder next to the EXE

Check these if you're experiencing issues:
- `sonorium.log` - Main application log
- `launcher_YYYYMMDD.log` - Startup and update logs

---

## Network Speakers

The standalone app can discover and stream to network speakers:

### DLNA Speakers
- UPnP/DLNA compatible speakers are automatically discovered
- Works with most smart speakers, soundbars, and AV receivers
- Speakers and PC must be on the same network

### Local Output
- Plays through your default Windows audio device
- Select "Local Audio" in the speaker list
- One local output at a time (your computer's speakers)

### Discovery Process

1. Open Sonorium web interface
2. Go to Settings → Speakers
3. Click "Refresh Speakers" to scan the network
4. Enable the speakers you want to use
5. Create a channel and select enabled speakers

---

## Command Line Options

The app supports command line arguments:

```
Sonorium.exe [options]

Options:
  --no-browser    Don't open web browser on startup
  --port PORT     Use different port (default: 8008)
  --help          Show help message
```

---

## Portable Mode

To run in portable mode (all data in the app folder instead of fallback locations):

1. Create a file named `portable.txt` in the same folder as `Sonorium.exe`
2. The app will store all config/themes/logs in that folder
3. Great for USB drives or synced folders

Note: By default, the app already stores data next to the EXE. Portable mode only matters if writing to the EXE location fails.

---

## Troubleshooting

### App Won't Start

**Windows SmartScreen warning:**
- Click "More info" → "Run anyway"
- This appears because the app isn't code-signed yet

**Port already in use:**
- Another app may be using port 8008
- Use `--port 8009` to use a different port
- Check if another Sonorium instance is running

**Antivirus blocking:**
- Some antivirus may flag new/unsigned executables
- Add an exception for Sonorium.exe

### No Sound

**Local playback:**
- Check volume in the web interface
- Check Windows volume mixer
- Ensure the correct audio device is default in Windows

**Network speakers:**
- Check speaker is powered on and connected to network
- Verify speaker shows as "Available" in Sonorium
- Try refreshing speakers in Settings

### Browser Doesn't Open

- Manually navigate to `http://localhost:8008`
- Check if a firewall is blocking local connections

### Network Speakers Not Found

- Ensure speakers and PC are on the same network/subnet
- Check that multicast/broadcast isn't blocked by router
- Some corporate/guest networks block device discovery
- Try manually entering the speaker's IP if discovery fails

---

## Building from Source

For developers who want to build the app:

```bash
# Clone the repository
git clone https://github.com/synssins/sonorium.git
cd sonorium/app

# Install dependencies
pip install -r requirements.txt
pip install pyinstaller

# Build
cd windows/src
pyinstaller Sonorium.spec
```

The built executable will be in `dist/Sonorium.exe`.

---

## Known Limitations

### Current Version (0.2.26)

**Not yet supported:**
- AirPlay / AirPlay 2 speakers
- Sonos native protocol
- Chromecast devices
- Multiple simultaneous local audio outputs

**Workarounds:**
- For AirPlay devices, use DLNA bridges or enable DLNA mode if available
- For Sonos, some models support DLNA input
- For Chromecast, this is planned for a future release

### Reporting Issues

If you encounter problems:
1. Check the `logs/` folder for error messages
2. Open an [Issue](https://github.com/synssins/sonorium/issues) on GitHub
3. Include your Sonorium version and relevant log snippets
