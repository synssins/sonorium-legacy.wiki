# Standalone Windows App

Sonorium is also available as a standalone Windows application that runs without Home Assistant. This guide covers installation, features, and the automatic update system.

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
3. Place it anywhere you'd like (e.g., `C:\Program Files\Sonorium\` or your Desktop)
4. Double-click to run

No installation required—it's a single portable executable.

### First Run

On first launch:
1. Windows may show a SmartScreen warning (click "More info" → "Run anyway")
2. The app creates a config folder at `%APPDATA%\Sonorium\`
3. A web browser opens to the Sonorium interface at `http://localhost:8008`
4. Bundled themes (Sleigh Ride, Tavern) are automatically installed

## Features

The standalone app includes:
- All theme mixing features (playback modes, presence, volume, presets)
- Local speaker output (plays through your default audio device)
- Network speaker discovery (Chromecast, DLNA devices on your network)
- Theme import/export
- Plugin system

### Differences from HA Addon

| Feature | Standalone App | HA Addon |
|---------|---------------|----------|
| Speaker discovery | Network scan (Chromecast, DLNA) | Home Assistant media_players |
| Multi-zone | Via network speakers | Via HA speakers + channels |
| Configuration | Local config file | HA addon settings |
| Updates | Automatic self-update | HA addon store |

---

## Automatic Updates

The standalone app includes a built-in automatic update system that checks for new versions and can update itself without manual downloads.

### How Updates Work

1. **Automatic check**: On startup, the app checks GitHub releases for newer versions
2. **Notification**: If an update is available, a dialog appears showing:
   - New version number
   - Release notes (what's changed)
   - Download size
3. **One-click install**: Click "Download & Install" to update
4. **Seamless restart**: The app restarts with the new version
5. **Playback recovery**: If music was playing, it automatically resumes after the update

### Update Dialog

When an update is available, you'll see:

```
┌─────────────────────────────────────────┐
│     Sonorium v0.2.0-alpha Available     │
│     Current version: v0.1.9-alpha       │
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

### Config Location

Settings are stored in: `%APPDATA%\Sonorium\config.json`

### Themes Location

Themes are stored in: `%APPDATA%\Sonorium\themes\`

To add themes manually, create folders here with audio files.

### Logs

Logs are stored in: `%APPDATA%\Sonorium\logs\`

Check these if you're experiencing issues.

---

## Network Speakers

The standalone app can discover and stream to network speakers:

### Chromecast / Google Cast
- Automatically discovered on your local network
- Appears in speaker selection
- Requires speakers and PC on same network

### DLNA Speakers
- UPnP/DLNA compatible speakers are discovered
- Works with many smart speakers and receivers

### Local Output
- Plays through your default Windows audio device
- Select "Local Speaker" in the speaker list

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

To run in portable mode (all data in the app folder instead of AppData):

1. Create a file named `portable.txt` in the same folder as `Sonorium.exe`
2. The app will store all config/themes/logs in that folder
3. Great for USB drives or synced folders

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

**Check:**
- Volume in the web interface
- Windows volume mixer
- Correct audio device selected in Windows

### Browser Doesn't Open

- Manually navigate to `http://localhost:8008`
- Check if a firewall is blocking local connections

### Network Speakers Not Found

- Ensure speakers and PC are on the same network
- Check that multicast/broadcast isn't blocked
- Some corporate networks block device discovery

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
