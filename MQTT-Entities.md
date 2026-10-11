# MQTT Entities Reference

Sonorium publishes the following entities for each channel via MQTT Discovery.

## Entity Naming Convention

All entities follow this pattern:
```
{domain}.sonorium_{channel_name}_{entity_type}
```

Where `{channel_name}` is your channel name with spaces converted to underscores and lowercased.

**Example:** A channel named "Master Bedroom" creates entities like:
- `switch.sonorium_master_bedroom_play`
- `select.sonorium_master_bedroom_theme`
- `select.sonorium_master_bedroom_playlist`
- `number.sonorium_master_bedroom_volume`

---

## Per-Channel Entities

These entities are created for each channel you create in Sonorium.

### Play Switch
**Entity:** `switch.sonorium_{channel}_play`

Controls playback for this channel.

| State | Description |
|-------|-------------|
| `on` | Channel is playing |
| `off` | Channel is stopped |

**Services:**
- `switch.turn_on` - Start playback
- `switch.turn_off` - Stop playback
- `switch.toggle` - Toggle playback

---

### Theme Select
**Entity:** `select.sonorium_{channel}_theme`

Select which theme to play on this channel.

| Attribute | Description |
|-----------|-------------|
| `options` | List of available theme names |
| `state` | Currently selected theme name (or empty) |

**Services:**
```yaml
service: select.select_option
target:
  entity_id: select.sonorium_bedroom_theme
data:
  option: "Primeval Forest"
```

---

### Preset Select
**Entity:** `select.sonorium_{channel}_preset`

Select a preset for the current theme, or start one of its sequences. Options update automatically when you change themes. Each channel keeps its own preset, so two channels on one theme can use different presets.

The options are `(None)`, the theme's presets by name, then its sequences as "*name* (sequence)", for example `Gentle storm (sequence)`.

- A preset glides the mix to it over 3 seconds and stops a running sequence.
- A sequence option starts that sequence from its first preset.
- `(None)` clears the preset (the theme's own settings) and stops a sequence.

While a sequence runs (picked here or by a playlist entry), the state is its option.

| Attribute | Description |
|-----------|-------------|
| `options` | `(None)`, the theme's presets, then its sequences |
| `state` | The preset or sequence playing, or `(None)` |

**Services:**
```yaml
service: select.select_option
target:
  entity_id: select.sonorium_bedroom_preset
data:
  option: "Thunderstorm Heavy"
```

Start a sequence:
```yaml
service: select.select_option
target:
  entity_id: select.sonorium_bedroom_preset
data:
  option: "Gentle storm (sequence)"
```

The "nothing" option is `(None)`, not `None`: Home Assistant reads a `None` state as "no option" and would show the entity as unknown. Commands accept `None`, `(None)` or an empty payload.

---

### Playlist Select
**Entity:** `select.sonorium_{channel}_playlist`

Play a playlist on this channel.

| Attribute | Description |
|-----------|-------------|
| `options` | `(None)` and every playlist by name |
| `state` | The playlist playing, or `(None)` |

Picking a playlist plays it on the channel from its first entry. `(None)` stops the playlist; the channel keeps playing its theme.

**Services:**
```yaml
service: select.select_option
target:
  entity_id: select.sonorium_bedroom_playlist
data:
  option: "Evening"
```

---

### Next Button
**Entity:** `button.sonorium_{channel}_next`

Skips to the playlist's next entry, or, with no playlist, the sequence's next preset. Ignored when the channel is stopped or nothing is running.

**Services:**
```yaml
service: button.press
target:
  entity_id: button.sonorium_bedroom_next
```

---

### Step Sensor
**Entity:** `sensor.sonorium_{channel}_step`

What the playlist and sequence are on, for example `Evening: Storm (2/3) | Gentle storm: Rain (2/3)`, or `Off`.

Its attributes are the channel's `sequence` and `playlist` status (see [API Reference](API-Reference#sequences-and-playlists)): the step or entry, and when the next one starts (`next_change_at`, `seconds_until_change`).

---

### Volume Number
**Entity:** `number.sonorium_{channel}_volume`

Adjust channel volume.

| Attribute | Value |
|-----------|-------|
| `min` | 0 |
| `max` | 100 |
| `step` | 1 |
| `unit_of_measurement` | % |

**Services:**
```yaml
service: number.set_value
target:
  entity_id: number.sonorium_bedroom_volume
data:
  value: 50
```

---

### Status Sensor
**Entity:** `sensor.sonorium_{channel}_status`

Shows the current playback status.

| State | Description |
|-------|-------------|
| `playing` | Channel is actively playing |
| `stopped` | Channel is stopped |
| `loading` | Theme is loading |

---

### Speakers Sensor
**Entity:** `sensor.sonorium_{channel}_speakers`

Shows which speakers are assigned to this channel.

| State | Description |
|-------|-------------|
| `Speaker 1, Speaker 2` | Comma-separated list of speaker names |
| `No speakers` | No speakers assigned |

---

## Global Entities

These entities provide system-wide control.

### Session Select (picks a channel)
**Entity:** `select.sonorium_session`

Switch between channels. Useful for controlling which channel receives global commands.

| Attribute | Description |
|-----------|-------------|
| `options` | List of all channel names |
| `state` | Currently selected channel |

---

### Global Play Switch
**Entity:** `switch.sonorium_global_play`

Start/stop playback on the currently selected channel.

---

### Global Theme Select
**Entity:** `select.sonorium_global_theme`

Select theme for the currently selected channel.

---

### Global Preset Select
**Entity:** `select.sonorium_preset`

Select preset for the currently selected channel. It has the same options as the channel's Preset select, sequences included.

---

### Global Volume
**Entity:** `number.sonorium_volume`

Adjust volume for the currently selected channel.

---

### Active Sessions Sensor
**Entity:** `sensor.sonorium_global_active_sessions`

Shows the number of channels currently playing.

| State | Description |
|-------|-------------|
| `0` | No channels playing |
| `3` | Three channels playing |

---

### Stop All Switch
**Entity:** `switch.sonorium_stop_all`

Stops all playing channels when turned on. Automatically turns off after stopping.

---

## Device Information

All entities are grouped under a single device in Home Assistant:

- **Name:** Sonorium
- **Manufacturer:** Sonorium
- **Model:** Ambient Mixer

This allows you to see all Sonorium entities together in the device view.

---

## Troubleshooting

### Entities Show "Unavailable"
1. Check that the Sonorium addon is running
2. Verify MQTT is connected (check addon logs)
3. Try restarting the addon

### Theme/Preset Shows UUID Instead of Name
Update to addon version 1.2.40 or later, which displays human-readable names.

### Entities Not Appearing
1. Ensure MQTT integration is configured in HA
2. Check that you've created at least one channel in Sonorium
3. Look for errors in the addon logs

### A Sequence Select Is Left Over
Earlier test builds had a separate `select.sonorium_{channel}_sequence`. It is gone: sequences are options of the Preset select. Sonorium removes the old entity at startup.

### Old/Stale Entities
Sonorium v1.2.40+ automatically cleans up stale entities. If you have old entities from previous versions, you may need to manually remove them from the HA entity registry.
