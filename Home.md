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
- **[Plugins](Plugins)** - Install, update, switch off and remove plugins
- **[Advanced Settings](Advanced-Settings)** - The playback values every theme uses
- **[Sign-in and Users](Sign-in-and-Users)** - Accounts, roles, keys and Link App

### Home Assistant Integration
- **[HA Integration](Home-Assistant-Integration)** - How Sonorium integrates with Home Assistant
- **[MQTT Entities](MQTT-Entities)** - Control Sonorium from your HA dashboard
- **[Dashboard Cards](Dashboard-Cards)** - Sonorium's cards for Home Assistant dashboards
- **[Dashboard Examples](Dashboard-Examples)** - Sample dashboard cards and configurations
- **[Automation Examples](Automation-Examples)** - Morning alarms, schedules, and triggers

### Reference
- **[API Reference](API-Reference)** - REST API for automation
- **[Plugin Development](Plugin-Development)** - Writing plugins
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

## What is Sonorium?

Sonorium plays ambient soundscapes, such as rain, a forest or a busy tavern, on the speakers in your home. Instead of one recording on repeat, it layers several recordings and keeps changing how each one plays, so the sound doesn't loop noticeably.

### Three Ways to Run Sonorium

| | Home Assistant Addon | Docker | Standalone Windows App |
|---|---|---|---|
| **Best for** | Smart home integration | Any Docker host, with or without HA | Desktop use, no HA needed |
| **Speakers** | HA media_player entities | Google Cast, Sonos, DLNA, AirPlay, LinkPlay, HEOS, plus HA speakers if connected | Local audio, DLNA, Sonos, Arylic/Linkplay |
| **Install** | One-click from HA addon store | `ghcr.io/synssins/sonorium:latest` ([how](https://github.com/synssins/sonorium#docker)) | Download single EXE, run anywhere |
| **Updates** | Via HA addon store | Pull the new image | Automatic self-update |

### Why Ambient Sound?

Ambient sound can help with focus, relaxation, sleep and sensory comfort: it masks distracting noises without demanding attention. That only works if it doesn't sound like a loop, which is what Sonorium's playback modes are for.

### Key Features

- **Multi-Zone Audio** - Several channels at once (6 by default, up to 10), each playing its own theme on its own speakers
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

### Coming in the next release

These are on the development branch and will be in the next release. The pages linked below describe them already.

- **Sign-in.** Accounts with two roles, Admin and User. A new install asks for an admin account on the first visit; an update changes nothing until you create one and turn on **Require login**. **Settings → Users & devices** lists each person's browsers and phones. See [Sign-in and Users](Sign-in-and-Users).
- **Keys.** **Settings → Keys** makes keys for devices and programs, each allowed only the items checked on it. See [Keys](Sign-in-and-Users#keys).
- **Link App.** A QR code on the **Channels** page links a phone to your account. See [Link App](Sign-in-and-Users#link-app).
- **HTTPS and sonorium.local.** Port 8808 serves the web UI and API over HTTPS. The Docker version announces itself as `sonorium.local`.
- **Plugins.** Built-in plugins can be uninstalled like any other, and each plugin's settings show under its form on **Settings → Plugins**. Theme Merge 2.0 merges into a new theme or into either theme, with groups, linked files and presets. See [Plugins](Plugins).
- **Plugin framework.** Plugins can follow events, control channels, run on a schedule, answer webhook triggers and send notifications. See [Plugin Development](Plugin-Development).
- **Settings → Advanced.** The playback values every theme uses, such as the wait between Intermittent plays and the fade times. See [Advanced Settings](Advanced-Settings).
- **Dashboard cards.** Sonorium's Home Assistant cards, installed automatically when Home Assistant and MQTT are linked, in four layouts. See [Dashboard Cards](Dashboard-Cards).

### Home Assistant Addon v1.6.1: Refinements

Refinements across Sonorium, with the Theme Editor and Channels page restructured.

- **Sequences** play a theme's presets one after another, gliding from one to the next: a mild summer storm that becomes a heavy one.
- **Playlists** play several themes one after another on a channel.
- **Ebb & Flow:** tracks can be configured with a minimum and maximum volume, and will automatically move to any value between those two limits randomly for a period of time.
- **Listen in your browser:** the headphones button on a channel plays it on the device you're using.

Your themes are converted the first time this version starts: Auto tracks and Intrusion groups are retired. Each theme keeps backups of its old settings files (`*.pre-auto.bak`, `*.pre-links.bak`, `*.pre-duration.bak`).

![Channels](https://raw.githubusercontent.com/synssins/sonorium/main/screenshots/Channels.png)

#### Channels
- **Theme or playlist.** The two buttons to the right of a channel's fields choose whether it plays one theme or a playlist.
- **Speaker mute.** The speaker button next to a channel's volume silences its speakers. It works on every kind of speaker. Speakers can take a few seconds to go quiet.
- **Listen in your browser.** The headphones button plays the channel on the device you're using, with its own volume, even while the speakers are stopped. Start listening on headphones, add speakers, then press Play: the speakers join the same stream without a break. Stop stops the speakers only.

#### Theme Editor
- **Sections.** Tracks are listed by how they play: **Unassigned**, **Background**, **Intermittent** and **Ebb & Flow**. Changing a track's Mode, or dragging it to another section, moves it there.
- **Unassigned.** Uploads and files added from another theme start here, and don't play until you give them a Mode.
- **Groups belong to a section.** A Background group is a Merry-go-round, an Intermittent group takes turns, an Ebb & Flow group plays every file at once.
- **Files from another theme** can go in any section or group. Intrusion groups are retired.
- **Auto is retired.** Each Auto track keeps playing the way it did.

#### Sequences and playlists
- **Sequences.** A sequence plays some of a theme's presets in the order you choose, each for a random time in a range, gliding from one to the next. At the end it plays the list backwards, starts again or stops. For example, a mild summer storm that becomes a heavy one. Make them from **Sequences** in the Theme Editor; pick them from a channel's Preset menu. In Home Assistant they are options of the channel's Preset select, as "*name* (sequence)".
- **While playing.** In a sequence, a preset's ⋯ › Advanced… has a **While playing** tab: the Theme Editor's controls, for that step only. Anything you don't change follows the preset.
- **Advanced transitions.** The same window sets how each track comes in and leaves at a step: Gusts, Swell, Build, Distance or Start fresh (and Gusts dying down, Smooth fade, Thin out, Recede or Finish then stop), in any combination, starting up to 90 seconds before the step.
- **Playlists.** The new **Playlists** page holds themes that play one after another on a channel, each with a preset or sequence if you want one, in order or shuffled, for a random time in the playlist's range, once or on repeat. Home Assistant gets a Playlist select, a Next button and a Step sensor for each channel.
- **Theme cycling became playlists.** A channel's theme cycling is turned into a playlist the first time this version starts.

#### Playback
- **Ebb & Flow.** Tracks can be configured with a minimum and maximum volume, and will automatically move to any value between those two limits randomly for a period of time. This interval is controlled by the Duration and Rise sliders. Duration increases or decreases the amount of time the track is at a value, while the Rise increases or decreases the speed at which the track reaches that value.
- **Pause between plays.** An Ebb & Flow track can play its file once, fade out at the end and stay quiet for a random time before it comes back. In an Ebb & Flow group, this keeps at least one file playing at all times.
- **File fades.** **Fade in** and **Fade out** in a track's ⋯ menu soften a file that starts or ends abruptly, every time it starts or ends. Leave them empty for sounds that should hit hard, like a thunder crack.
- **Gaps in presets.** An Intermittent group's **Gap** is saved in presets, so one preset can bring the thunder more often than another.
- **Channels fade in and out** when they start and stop, instead of cutting (#34).
- **Preset glides.** Picking a preset glides the mix to it over 3 seconds; a sequence glides over its ramp time.
- **Smooth volume changes.** Volume sliders ease to the new level instead of jumping.
- An exported theme keeps all of its settings, presets and sequences.

#### Fixes
- Saving a preset now changes channels that are playing it.
- **Crossfade** and **Master output gain** on **Settings → Audio Settings** now change the sound in the Home Assistant app. Crossfade also sets how long a channel fades in and out.
- After a confirmation on a settings page, an empty box could stay on the screen.

See [Sequences and Playlists](Sequences-and-Playlists), and the [full release notes](https://github.com/synssins/sonorium/blob/main/sonorium_addon/README.md#whats-new).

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

A theme's tracks play in one of three modes: **Background** (all the time), **Intermittent** (now and then) or **Ebb & Flow** (all the time, moving between a minimum and maximum volume). New files wait in **Unassigned** until you give them a mode. See [Track Settings](Track-Settings).

A **preset** is a saved version of a theme's mix: the same storm with the thunder off, or the rain louder. Each channel keeps its own preset. See [Presets](Presets).

## Creating Realistic Soundscapes

The key to natural-sounding ambience is **variation**. Real environments aren't static—rain intensity changes, wind comes and goes, birds call at irregular intervals.

**Example: Realistic Rainstorm**

Instead of rain that plays at constant volume forever:
- Set rain to **Ebb & Flow** - it swells and eases off like real rain
- Put thunder cracks in an **Intermittent group** - occasional rumbles that take turns, never overlapping
- Set wind to **Ebb & Flow** with **Rise** toward Sudden - gusts that jump up and ease back down
- Set rain on a tin roof to **Ebb & Flow** with **Pause between plays** - it comes and goes

The result sounds like weather outside an open window rather than a recording on repeat.

## Getting Help

- Check the [Troubleshooting](Troubleshooting) guide for common issues
- The Sonorium version and install type (Home Assistant app or Docker) are shown at the bottom left of the menu. On a phone, open the menu with the button in the top bar. Include them when you report a problem.
- Open an [Issue](https://github.com/synssins/sonorium/issues) on GitHub
- See the [API Reference](API-Reference) for automation integration
