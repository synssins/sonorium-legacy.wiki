# Sonorium Wiki

Welcome to the Sonorium documentation! Sonorium is a multi-zone ambient soundscape mixer for Home Assistant.

## Quick Links

- **[Getting Started](Getting-Started)** - Installation and first steps
- **[Themes](Themes)** - Understanding and organizing your audio
- **[Track Settings](Track-Settings)** - Fine-tune how each track plays
- **[Presets](Presets)** - Save and load track configurations
- **[Speakers](Speakers)** - Setting up your audio destinations
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

## What is Sonorium?

Sonorium lets you create immersive ambient audio environments throughout your home. Stream layered soundscapes—from distant thunder and rainfall to forest ambiance and ocean waves—to any combination of speakers in your Home Assistant setup.

### Key Features

- **Multi-Zone Audio** - Run up to 6 independent channels, each streaming to different speakers
- **Theme-Based Organization** - Group audio files into themes (Thunder, Forest, Ocean, etc.)
- **Track Mixer** - Control volume, presence, and playback behavior for each track
- **Presets** - Save your favorite track configurations and switch between them instantly
- **Live Speaker Control** - Add or remove speakers without stopping playback

## How It Works

1. **Themes** contain audio files that blend together (rain + thunder + wind)
2. **Channels** stream a theme to one or more speakers
3. **Track Settings** let you customize how each audio file plays in the mix
4. **Presets** save your track configurations for quick recall

### About Presets

Presets are saved snapshots of a theme's track settings. Each preset stores:
- Which tracks are enabled or muted
- Volume and presence levels for each track
- Playback modes (continuous, sparse, etc.)
- Exclusive and seamless loop flags

This lets you create multiple versions of the same theme. For example, a "Thunderstorm" theme might have:
- **Light Rain** preset: Thunder muted, rain at 50% presence
- **Heavy Storm** preset: All tracks enabled, thunder at high presence
- **Sleep Mode** preset: Only soft rain, everything else muted

Switch between presets instantly from the channel card or theme editor—no need to manually adjust each track every time.

## Getting Help

- Check the [Troubleshooting](Troubleshooting) guide for common issues
- Open an [Issue](https://github.com/synssins/sonorium/issues) on GitHub
- See the [API Reference](API-Reference) for automation integration
