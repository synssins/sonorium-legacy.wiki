# Sonorium Wiki

Welcome to the Sonorium documentation! Sonorium is a multi-zone ambient soundscape mixer available as both a **Home Assistant addon** and a **standalone Windows application**.

**Home Assistant Addon Version: 1.6.0**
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
- **Track Mixer** - Control volume, interval, and playback mode for each track
- **Groups** - Folders inside a theme: tracks that take turns (Intermittent), a continuous bed (Merry-go-round), or a layer a preset turns on (Intrusion)
- **Presets** - Save your favorite track configurations; each channel keeps its own preset
- **Live Speaker Control** - Add or remove speakers without stopping playback
- **Mobile-Friendly** - Works on phones and tablets; the menu opens from the top bar
- **Help on Every Page** - The **?** in the top bar explains the page you're on
- **Local Playback** - Standalone app plays directly through your computer's speakers

## What's New

### Home Assistant Addon v1.6.0: Merry-go-round and Intrusions

Groups now have three modes. **Merry-go-round** turns a few recordings of the same scene into one continuous bed that never repeats the same way. **Intrusion** lets a preset bring in sounds from another theme, like rain over a campsite, without copying any files. Tracks now fade in and out over 3 seconds when a preset turns them on or off.

#### Themes and playback
- **Group modes** - A group's Mode is **Intermittent** (one track at a time with a gap, as before), **Merry-go-round** or **Intrusion**. Pick it in the group's row in the Theme Editor.
- **Merry-go-round** - One file plays, then crossfades into another picked at random, never the same one twice in a row. The group's **Crossfade** sets the overlap. A single file crossfades into itself, which also fixes recordings that fade in and out on their own.
- **Intrusions** - An Intrusion group's tracks keep their own mode and settings. It can hold files **linked** from other themes: **⋯ › Add from another theme** opens a picker where you preview a theme's files and tick the ones you want. Linked files start muted and are turned on by presets. A linked file whose source is gone shows **Missing**.
- **Preset marks** - ★ marks the default preset; ⚭ marks a preset that turns intrusion tracks on. Both show in the Theme Editor, on the channel cards and in the channel's Edit dialog.
- **Smooth preset changes** - A track that a preset (or the mute button) turns on or off fades in or out over 3 seconds.
- **Moving linked files** - Moving a linked file to a normal group or out to the theme asks first, then copies the file in. Exports copy linked files in, so a shared theme is complete.

#### Theme Editor
- Moving a track, and renaming or deleting a group, show at once.
- Track preview plays at the track's own volume and works for muted and linked tracks.
- Messages show as small notices at the top right. Gap or Crossfade sits under the group's name.
- New themes can be edited, saved and given presets straight away.

#### Fixes
- A new theme said "Theme not found" in the editor until Sonorium restarted, Preview mix showed an error when it restarted after a change, and more. See the [full release notes](https://github.com/synssins/sonorium/blob/main/sonorium_addon/README.md#whats-new).

#### Known issue
- In the Home Assistant app, **Crossfade** and **Master output gain** on **Settings → Audio Settings** are saved but don't change the sound yet.

### Home Assistant Addon v1.5.0 (major release: Themes 2.0)

Your themes are converted automatically the first time 1.5.0 starts. Each theme's old settings file is kept next to it as `metadata.json.pre-presets.bak`.

#### Themes and playback
- **Groups** - A folder inside a theme is a group: its tracks take turns, one at a time, never overlapping, with a random gap between them. This replaces the per-track **Exclusive** switch.
- **Weight** - The group picks the next track by weight; a track's Interval sets how fast the weight wears off. The same track never plays twice in a row.
- **Grouped tracks play whole** - On its turn a track plays its whole file once, start to finish, with no fade.
- **A preset per channel** - Two channels can play the same theme with different presets.
- **New files join right away** - Files added to a playing theme join the mix at once; removed files leave it. Nothing restarts.
- **New mode names** - Continuous is now **Background**, Sparse is **Intermittent**, Presence is **Ebb & Flow**. The "How often" slider is now **Interval**. Saved settings keep working.
- **Steadier sound** - The mix keeps an even level as tracks come and go, without clipping.

#### Interface
- **Theme Editor** rebuilt: tracks in one table, groups as sections you can collapse, live changes, **Preview mix**, and a **?** help panel.
- **Themes page** rebuilt: search, category chips, sort, cards or a list.
- **Every page** has the same top bar, with page buttons and **?** help on the right. Settings pages are compact and left-aligned.
- **Phones:** a top bar with the menu button is always there; nothing scrolls sideways.

#### Docker and standalone
- Remove a Home Assistant or MQTT connection without a restart.
- Floors and areas can be added and edited outside the Home Assistant app.

#### Fixes
- A memory leak while playing, tracks in a group overlapping after a stall, presets changing settings they hadn't saved, and more. See the [full release notes](https://github.com/synssins/sonorium/blob/main/sonorium_addon/README.md#whats-new).

#### Known issue
- In the Home Assistant app, **Crossfade** and **Master output gain** on **Settings → Audio Settings** are saved but don't change the sound yet.

### Previous Versions

#### Home Assistant Addon v1.2.66

##### Google Cast Streaming Fixed
- **HA API Fallback** - When Cast device IP cannot be discovered (device on different VLAN, mDNS not working), Sonorium falls back to Home Assistant's `media_player.play_media` service. HA's native Cast integration knows how to reach the device.
- **mDNS Discovery** - Added zeroconf/mDNS network discovery as an additional IP resolution method.
- **Improved Device Detection** - Broader recognition of Cast devices (Nest Hub, Chromecast, Google Home).

##### Sonos WebSocket Fix
- **Large Installation Support** - Fixed "message too big" WebSocket error in HA installations with 9000+ devices by increasing message limit from 1MB to 10MB.

##### Settings → Speakers UI Restored
- **Floor/Room Hierarchy** - Fixed regression where Settings → Speakers showed a spinning circle instead of the floor/area/speaker tree view.

##### Sparse Playback Timing
- **Exclusive Track Spacing** - Increased minimum gap between exclusive tracks from 30s to 2 minutes. Prevents tracks like different lute songs from playing back-to-back.

#### Standalone App v0.2.48-dev (Beta)

- **HEOS Speaker Support (Beta)** - Denon/Marantz HEOS speakers via CLI protocol
- **HEOS Discovery** - Automatic detection of HEOS devices via SSDP and mDNS
- **pyheos Integration** - Uses pyheos library for reliable communication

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

Each track has a **mode**, a **volume** and an **interval**. There are four modes:

- **Background:** plays all the time, looping smoothly. Rain, wind, a fire.
- **Intermittent:** plays once, then goes quiet before playing again. *Interval* sets the wait. In a group, the group decides when it plays. Bird calls, a thunder crack, a door.
- **Ebb & Flow:** fades in, plays a while, fades out, then stays quiet before coming back. *Interval* sets how much of the time it's heard. Distant traffic, a passing crowd.
- **Auto:** picks for you. Under 15 seconds plays Intermittent, longer plays Ebb & Flow. At 100% *interval*, either plays as Background.

A **group** is a folder of tracks inside a theme. Its **Mode** sets how it plays: Intermittent plays one track at a time with a gap; Merry-go-round makes a continuous bed. An **Intrusion** group is a layer a preset turns on, and it can hold files linked from other themes.

See [Track Settings](Track-Settings) for detailed explanations with examples.

### About Presets

Presets are saved snapshots of a theme's track settings. Each preset stores:
- Which tracks are enabled or muted
- Volume and interval for each track
- Playback modes (Background, Intermittent, Ebb & Flow, Auto)
- Gapless flags and group settings

This lets you create multiple versions of the same theme. For example, a "Thunderstorm" theme might have:
- **Light Rain** preset: Thunder muted, rain at 50% Interval
- **Heavy Storm** preset: All tracks enabled, thunder at a high Interval
- **Sleep Mode** preset: Only soft rain, everything else muted

Switch between presets from the channel card or Theme Editor. Each channel keeps its own preset, so two channels on one theme can use different presets. Tracks a preset turns on or off fade in or out over 3 seconds.

## Creating Realistic Soundscapes

The key to natural-sounding ambience is **variation**. Real environments aren't static—rain intensity changes, wind comes and goes, birds call at irregular intervals.

**Example: Realistic Rainstorm**

Instead of rain that plays at constant volume forever:
- Set rain to **Ebb & Flow at 80% Interval** - it fades in and out like real rain intensity changing
- Put thunder cracks in a **group** - occasional rumbles that take turns, never overlapping
- Set wind to **Ebb & Flow at 60% Interval** - gusts come and go naturally
- Set distant traffic to **Ebb & Flow at 30% Interval** - appears occasionally, adding depth

The result: A soundscape that breathes and changes, feeling more like an open window than a loop.

## Getting Help

- Check the [Troubleshooting](Troubleshooting) guide for common issues
- The Sonorium version and install type (Home Assistant app or Docker) are shown at the bottom left of the menu. On a phone, open the menu with the button in the top bar. Include them when you report a problem.
- Open an [Issue](https://github.com/synssins/sonorium/issues) on GitHub
- See the [API Reference](API-Reference) for automation integration
