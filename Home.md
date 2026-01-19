# Sonorium Wiki

Welcome to the Sonorium documentation! Sonorium is a multi-zone ambient soundscape mixer available as both a **Home Assistant addon** and a **standalone Windows application**.

**Home Assistant Addon Version: 1.2.66**
**Standalone App Version: 0.2.48-dev (Beta)**

## Quick Links

### Getting Started
- **[Getting Started](Getting-Started)** - Installation and first steps (Home Assistant)
- **[Standalone Windows App](Standalone-App)** - Download and run without Home Assistant
- **[Requirements](Requirements)** - System requirements and compatibility

### Features
- **[Themes](Themes)** - Understanding and organizing your audio
- **[Track Settings](Track-Settings)** - Fine-tune how each track plays
- **[Presets](Presets)** - Save and load track configurations
- **[Speakers](Speakers)** - Setting up your audio destinations

### Home Assistant Integration
- **[HA Integration](Home-Assistant-Integration)** - How Sonorium integrates with Home Assistant
- **[MQTT Entities](MQTT-Entities)** - Control Sonorium from your HA dashboard
- **[Dashboard Examples](Dashboard-Examples)** - Sample dashboard cards and configurations
- **[Automation Examples](Automation-Examples)** - Morning alarms, schedules, and triggers

### Reference
- **[API Reference](API-Reference)** - REST API for automation
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

## What is Sonorium?

Sonorium lets you create immersive ambient audio environments throughout your home. Stream layered soundscapes—from distant thunder and rainfall to forest ambiance and ocean waves—to any combination of speakers.

### Two Ways to Run Sonorium

| | Home Assistant Addon | Standalone Windows App |
|---|---|---|
| **Best for** | Smart home integration | Desktop use, no HA needed |
| **Speakers** | HA media_player entities | Local audio, DLNA, Sonos, Arylic/Linkplay |
| **Install** | One-click from HA addon store | Download single EXE, run anywhere |
| **Updates** | Via HA addon store | Automatic self-update |

### Why Ambient Sound?

Ambient soundscapes are more than background noise—they can help with focus, relaxation, sleep, and sensory comfort. Sonorium lets you craft dynamic audio environments that feel alive and natural, not repetitive or artificial.

### Key Features

- **Multi-Zone Audio** - Run up to 6 independent channels, each streaming to different speakers
- **Theme-Based Organization** - Group audio files into themes (Thunder, Forest, Ocean, etc.)
- **Track Mixer** - Control volume, presence, and playback behavior for each track
- **Presets** - Save your favorite track configurations and switch between them instantly
- **Live Speaker Control** - Add or remove speakers without stopping playback
- **Mobile-Friendly** - Full responsive design works on phones and tablets
- **Local Playback** - Standalone app plays directly through your computer's speakers

## What's New

### Home Assistant Addon v1.2.66

#### Google Cast Streaming Fixed
- **HA API Fallback** - When Cast device IP cannot be discovered (device on different VLAN, mDNS not working), Sonorium falls back to Home Assistant's `media_player.play_media` service. HA's native Cast integration knows how to reach the device.
- **mDNS Discovery** - Added zeroconf/mDNS network discovery as an additional IP resolution method.
- **Improved Device Detection** - Broader recognition of Cast devices (Nest Hub, Chromecast, Google Home).

#### Sonos WebSocket Fix
- **Large Installation Support** - Fixed "message too big" WebSocket error in HA installations with 9000+ devices by increasing message limit from 1MB to 10MB.

#### Settings → Speakers UI Restored
- **Floor/Room Hierarchy** - Fixed regression where Settings → Speakers showed a spinning circle instead of the floor/area/speaker tree view.

#### Sparse Playback Timing
- **Exclusive Track Spacing** - Increased minimum gap between exclusive tracks from 30s to 2 minutes. Prevents tracks like different lute songs from playing back-to-back.

### Standalone App v0.2.48-dev (Beta)

- **HEOS Speaker Support (Beta)** - Denon/Marantz HEOS speakers via CLI protocol
- **HEOS Discovery** - Automatic detection of HEOS devices via SSDP and mDNS
- **pyheos Integration** - Uses pyheos library for reliable communication

### Previous Versions

#### Home Assistant Addon v1.2.40

- **Dashboard Integration** - MQTT entities for full dashboard control (session select, theme/preset dropdowns, play/stop, volume)
- **Human-Readable Names** - Theme and preset dropdowns show names instead of UUIDs
- **Reliable Entity Discovery** - Fixed timing issues where entities showed "unavailable" after restart
- **Auto-Session Selection** - First session auto-selected on startup for immediate control
- **Morning Alarms** - Use HA automations to wake up to ambient sounds

#### Home Assistant Addon v1.2.17

- **Direct Sonos Support with SoCo** - Native Sonos streaming using SoCo library with `force_radio=True` mode
- **Automatic Stream URL Detection** - No more manual IP configuration; speakers connect reliably with default `auto` setting
- **Sparse Playback Timing Fix** - Occasional sounds now correctly honor their presence-based timing from the start
- **Track Levels & Exclusive Groups** - Fixed volume levels when switching themes; exclusive tracks coordinate properly
- **Audio Encoding Improvements** - Fixed PyAV frame format to use `s16p` (planar) for proper stereo

#### Standalone App v0.2.47

- **Sonos Speaker Support** - Full Sonos integration using SoCo library for native device communication
- **Arylic/Linkplay HTTP API** - Reliable streaming via native HTTP API for Arylic and Linkplay speakers
- **Sparse Playback Fix** - Fixed timing issues where occasional sounds played immediately at theme start
- **Track Levels Fix** - Fixed incorrect volume levels when switching themes; exclusive groups now coordinate properly
- **Configuration Preservation** - Launcher settings persist correctly when core saves configuration changes
- **Audio Encoding Improvements** - Fixed PyAV frame format for proper stereo output

## How It Works

1. **Themes** contain audio files that blend together (rain + thunder + wind)
2. **Channels** stream a theme to one or more speakers
3. **Track Settings** let you customize how each audio file plays in the mix
4. **Presets** save your track configurations for quick recall

### Understanding Playback Modes

Sonorium offers four ways tracks can play. Understanding these helps you create more realistic soundscapes:

| Mode | Best For | How It Works |
|------|----------|--------------|
| **Continuous** | Background ambience (rain, wind, water) | Loops forever with smooth crossfade transitions |
| **Sparse** | Short sounds (bird calls, thunder) | Plays once, waits several minutes, plays again |
| **Presence** | Dynamic atmosphere (shifting rain, wind gusts) | Fades in and out smoothly over time |
| **Auto** | Most tracks | Chooses the best mode based on file length |

See [Track Settings](Track-Settings) for detailed explanations with examples.

### About Presets

Presets are saved snapshots of a theme's track settings. Each preset stores:
- Which tracks are enabled or muted
- Volume and presence levels for each track
- Playback modes (Continuous, Sparse, Presence)
- Exclusive and Gapless flags

This lets you create multiple versions of the same theme. For example, a "Thunderstorm" theme might have:
- **Light Rain** preset: Thunder muted, rain at 50% presence
- **Heavy Storm** preset: All tracks enabled, thunder at high presence
- **Sleep Mode** preset: Only soft rain, everything else muted

Switch between presets instantly from the channel card or theme editor.

## Creating Realistic Soundscapes

The key to natural-sounding ambience is **variation**. Real environments aren't static—rain intensity changes, wind comes and goes, birds call at irregular intervals.

**Example: Realistic Rainstorm**

Instead of rain that plays at constant volume forever:
- Set rain to **Presence mode at 80%** - it fades in and out like real rain intensity changing
- Set thunder to **Sparse mode at 15%** - occasional rumbles, not constant
- Set wind to **Presence mode at 60%** - gusts come and go naturally
- Set distant traffic to **Presence mode at 30%** - appears occasionally, adding depth

The result: A soundscape that breathes and changes, feeling more like an open window than a loop.

## Getting Help

- Check the [Troubleshooting](Troubleshooting) guide for common issues
- Open an [Issue](https://github.com/synssins/sonorium/issues) on GitHub
- See the [API Reference](API-Reference) for automation integration
