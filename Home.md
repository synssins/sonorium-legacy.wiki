# Sonorium Wiki

Welcome to the Sonorium documentation! Sonorium is a multi-zone ambient soundscape mixer available as both a **Home Assistant addon** and a **standalone Windows application**.

**Home Assistant Addon Version: 1.2.3**
**Standalone App Version: 0.2.26**

## Quick Links

- **[Getting Started](Getting-Started)** - Installation and first steps (Home Assistant)
- **[Standalone Windows App](Standalone-App)** - Download and run without Home Assistant
- **[Themes](Themes)** - Understanding and organizing your audio
- **[Track Settings](Track-Settings)** - Fine-tune how each track plays
- **[Presets](Presets)** - Save and load track configurations
- **[Speakers](Speakers)** - Setting up your audio destinations
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

## What is Sonorium?

Sonorium lets you create immersive ambient audio environments throughout your home. Stream layered soundscapes—from distant thunder and rainfall to forest ambiance and ocean waves—to any combination of speakers.

### Two Ways to Run Sonorium

| | Home Assistant Addon | Standalone Windows App |
|---|---|---|
| **Best for** | Smart home integration | Desktop use, no HA needed |
| **Speakers** | HA media_player entities | Local audio + DLNA network speakers |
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

### Standalone App v0.2.26

- **Production Ready** - First stable release of the Windows standalone app
- **DLNA/SSDP Streaming** - Stream to network speakers via DLNA protocol
- **Local Playback** - Play through your computer's default audio device
- **Channel-Based Architecture** - Smooth theme transitions without speaker reconnection
- **Auto-Updates** - Built-in update system with one-click install

### Home Assistant Addon v1.2.3

- **Responsive Track Mixer** - Track controls stack vertically on mobile screens
- **Tap-to-Close Menu** - Tap outside the sidebar to close it on mobile
- **Better Tooltips** - All track controls now have clear explanations
- **"Gapless" Rename** - "Seamless" renamed for clarity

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
