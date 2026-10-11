# Sonorium Wiki

Welcome to the Sonorium documentation! Sonorium is a multi-zone ambient soundscape mixer available as a **Home Assistant addon**, a **Docker** image and a **standalone Windows application**.

**Home Assistant Addon Version: 1.6.1**
**Standalone App Version: 0.2.48-dev (Beta)**

## Quick Links

### Getting Started
- **[Getting Started](Getting-Started)** - Install Sonorium, turn on a speaker, make a channel and play a theme
- **[Standalone Windows App](Standalone-App)** - Download and run without Home Assistant
- **[Requirements](Requirements)** - System requirements and compatibility

### Features
- **[Themes](Themes)** - Understanding and organizing your audio
- **[Track Settings](Track-Settings)** - Fine-tune how each track plays
- **[Presets](Presets)** - Save and load track configurations
- **[Sequences and Playlists](Sequences-and-Playlists)** - Let a channel change over time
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

### Three Ways to Run Sonorium

| | Home Assistant Addon | Docker | Standalone Windows App |
|---|---|---|---|
| **Best for** | Smart home integration | Any Docker host, with or without HA | Desktop use, no HA needed |
| **Speakers** | HA media_player entities | Google Cast, Sonos, DLNA, AirPlay, LinkPlay, HEOS, plus HA speakers if connected | Local audio, DLNA, Sonos, Arylic/Linkplay |
| **Install** | One-click from HA addon store | `ghcr.io/synssins/sonorium:latest` ([how](https://github.com/synssins/sonorium#docker)) | Download single EXE, run anywhere |
| **Updates** | Via HA addon store | Pull the new image | Automatic self-update |

### Why Ambient Sound?

Ambient soundscapes are more than background noise—they can help with focus, relaxation, sleep, and sensory comfort. Sonorium lets you craft dynamic audio environments that feel alive and natural, not repetitive or artificial.

### Key Features

- **Multi-Zone Audio** - Run up to 6 independent channels, each streaming to different speakers
- **Theme-Based Organization** - Group audio files into themes (Thunder, Forest, Ocean, etc.)
- **Track Mixer** - Tracks in sections by how they play (Background, Intermittent, Ebb & Flow), each with its own volume and interval or duration
- **Groups** - Folders inside a theme that play their section's way: a continuous bed (Background), tracks that take turns (Intermittent), or every file at once (Ebb & Flow)
- **Presets** - Save your favorite track configurations; each channel keeps its own preset
- **Sequences** - A theme's presets in turn, gliding from one to the next
- **Playlists** - Themes that play one after another on a channel
- **Listen in Your Browser** - The headphones button plays a channel on the device you're using
- **Live Speaker Control** - Add or remove speakers without stopping playback
- **Mobile-Friendly** - Works on phones and tablets; the menu opens from the top bar
- **Help on Every Page** - The **?** in the top bar explains the page you're on
- **Local Playback** - Standalone app plays directly through your computer's speakers

## What's New

### Home Assistant Addon v1.6.1: Refinements

Refinements across Sonorium, with the **Theme Editor** and **Channels** page restructured. A channel can now **change over time**. A **sequence** walks through a theme's presets, gliding from one to the next (a mild summer storm that becomes a heavy one), and a **playlist** plays themes one after another. **Ebb & Flow** sounds now rise and fall instead of coming and going. The Theme Editor sorts tracks into sections by how they play, and the Channels page is rebuilt: every channel is a block of the same size, with **Next**, **Recent changes**, a speaker **mute**, and a **headphones** button to listen in your browser.

Your themes are converted the first time this version starts: Auto tracks and Intrusion groups are retired, and each theme keeps backups of its old settings files (`*.pre-auto.bak`, `*.pre-links.bak`, `*.pre-duration.bak`).

![Channels](https://raw.githubusercontent.com/synssins/sonorium/main/screenshots/Channels.png)

#### Channels page
- **Every channel is a block of the same size.** Its theme's icon, name and speakers at the top, with Edit (✎) and ⋯ (Delete and more).
- **Theme or playlist.** Two buttons right of the fields switch what the channel plays: the palette plays a theme (Theme and Preset), the playlist icon plays a playlist (Playlist and Playing).
- **Now and Next.** The line under the fields shows the sequence step or playlist entry playing and when the next one starts. **Next** skips ahead.
- **Recent changes.** The channel's latest changes with their times.
- **Speaker mute.** The speaker button left of the Volume slider mutes the speakers: the sound sent to them goes silent, on any kind of speaker. It turns red while muted.
- **Listen in your browser.** The headphones button plays the channel on the device you're using, with its own volume slider, even while the speakers are stopped. Stop stops the speakers only.
- **Stop is red.**

#### Theme Editor
- **Sections.** Tracks sit in sections by how they play: **Unassigned**, **Background**, **Intermittent** and **Ebb & Flow**, each with its own **New group**. Change a track's Mode, or drag it into another section or group, and it moves there.
- **Unassigned.** Uploads and files added from another theme land here. Nothing in it plays until you pick a Mode or drag it into a section.
- **Groups belong to their section.** Background groups are Merry-go-round, Intermittent groups take turns, Ebb & Flow groups play every file at once.
- **Files from another theme go anywhere.** Intrusion groups are retired: a linked file is an ordinary file that can sit in any section or group. A preset that turns one on still shows ⚭.
- **Auto is retired.** Each Auto track becomes the mode it was playing as.
- **Revert changes** puts settings back as they were when Save was last pressed.

#### Sequences and playlists
- **Sequences.** A theme's presets in the order you choose, each for a random time in a range, gliding into the next. Listed in the Preset menu after the presets; in Home Assistant as "*name* (sequence)" options of the Preset select.
- **While playing** and **Advanced transitions** change how tracks play and how they come in and leave, for one step of a sequence.
- **Playlists.** The new **Playlists** page holds themes that play one after another. Home Assistant gets a Playlist select, a Next button and a Step sensor for each channel.
- **Theme cycling became playlists**, once, on the first start of this version.

See [Sequences and Playlists](Sequences-and-Playlists).

#### Playback
- **Ebb & Flow rises and falls** between the two knobs of its Volume slider. **Duration** sets how long each rise and fall takes; **Rise** sets how fast it rises: Gradual, or Sudden like gusts of wind.
- **Pause between plays.** An Ebb & Flow track can play its file once, fade out at its end and pause before it comes back.
- **Ebb & Flow groups** play every file at once, each rising and falling on its own.
- **File fades.** **Fade in** and **Fade out** in a track's ⋯ menu, for a file that starts or ends abruptly.
- **Gaps in presets.** A group's Intermittent **Gap** is saved in presets.
- **Channels fade in and out** when they start and stop. **Preset changes glide** over 3 seconds.

#### Fixes
- Saving a preset now changes channels that are playing it.
- **Crossfade** and **Master output gain** on **Settings → Audio Settings** now change the sound in the Home Assistant app.

See the [full release notes](https://github.com/synssins/sonorium/blob/main/sonorium_addon/README.md#whats-new).

### Home Assistant Addon v1.6.0: Merry-go-round

- **Merry-go-round** turns a few recordings of the same scene into one continuous bed that crossfades from file to file and never repeats the same way. In 1.6.1, every Background group is a Merry-go-round.
- **Files from another theme** could be linked into a theme without copying them. (1.6.0 put them in Intrusion groups, which 1.6.1 retired.)
- **Preset marks:** ★ marks the default preset; ⚭ marks a preset that turns on a file from another theme.
- Tracks fade in and out over 3 seconds when a preset turns them on or off.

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
2. **Channels** stream a theme (or a playlist) to one or more speakers
3. **Track Settings** let you customize how each audio file plays in the mix
4. **Presets** save your track configurations for quick recall
5. **Sequences** play a theme's presets in turn; **playlists** play themes one after another

### Understanding Playback Modes

Each track has a **mode** and a **volume**; the rest depends on its section. Tracks sit in sections by how they play:

- **Background:** plays all the time, looping smoothly. Rain, wind, a fire.
- **Intermittent:** plays once, then goes quiet before playing again. *Interval* sets the wait. In a group, the group decides when it plays. Bird calls, a thunder crack, a door.
- **Ebb & Flow:** always heard, but never at one level: it rises and falls between the two knobs of its Volume slider, gliding from one level to the next, never the same way twice. *Duration* sets how long each rise and fall takes, from shorter to longer. Wind, surf, rain that gusts.
- **Unassigned:** uploads and files added from another theme start here. Nothing here plays. Pick each file's Mode, or drag it into a section or a group.

- **Groups:** a group belongs to its section and plays that section's way: Background groups are Merry-go-round, Intermittent groups take turns, Ebb & Flow groups play every file at once. Make one with the section's New group.

See [Track Settings](Track-Settings) for detailed explanations with examples.

### About Presets

Presets are saved snapshots of a theme's track settings. Each preset stores:
- Which tracks are enabled or muted
- Volume and interval (or duration) for each track
- Playback modes (Background, Intermittent, Ebb & Flow)
- Gapless flags and group settings, including an Intermittent group's Gap

This lets you create multiple versions of the same theme. For example, a "Thunderstorm" theme might have:
- **Light Rain** preset: Thunder muted, rain quiet
- **Heavy Storm** preset: All tracks enabled, thunder at a high Interval
- **Sleep Mode** preset: Only soft rain, everything else muted

Switch between presets from the channel card or Theme Editor. Each channel keeps its own preset, so two channels on one theme can use different presets. Picking a preset glides the mix to it over 3 seconds. A [sequence](Sequences-and-Playlists) plays presets in turn, like a storm that rolls in and passes over.

## Creating Realistic Soundscapes

The key to natural-sounding ambience is **variation**. Real environments aren't static—rain intensity changes, wind comes and goes, birds call at irregular intervals.

**Example: Realistic Rainstorm**

Instead of rain that plays at constant volume forever:
- Set rain to **Ebb & Flow** - it swells and eases off like real rain
- Put thunder cracks in an **Intermittent group** - occasional rumbles that take turns, never overlapping
- Set wind to **Ebb & Flow** with **Rise** toward Sudden - gusts that jump up and ease back down
- Set rain on a tin roof to **Ebb & Flow** with **Pause between plays** - it comes and goes

The result: A soundscape that breathes and changes, feeling more like an open window than a loop.

## Getting Help

- Check the [Troubleshooting](Troubleshooting) guide for common issues
- The Sonorium version and install type (Home Assistant app or Docker) are shown at the bottom left of the menu. On a phone, open the menu with the button in the top bar. Include them when you report a problem.
- Open an [Issue](https://github.com/synssins/sonorium/issues) on GitHub
- See the [API Reference](API-Reference) for automation integration
