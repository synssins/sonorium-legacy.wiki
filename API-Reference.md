# API Reference

Sonorium provides a REST API for automation and integration. All endpoints are accessible at `http://YOUR_HA_IP:8008/api/`.

## Streams

### Get Theme Stream
```
GET /stream/{theme_id}
```
Returns an audio/mpeg stream for direct playback.

### Get Channel Stream
```
GET /stream/channel{n}
```
Returns the audio stream for channel N (1-6).

**Example:** `GET /stream/channel1`

---

## Status

### Get System Status
```
GET /api/status
```

**Response:**
```json
{
  "version": "1.2.0",
  "current_theme": "Tavern",
  "themes": [...],
  "v2_enabled": true,
  "sessions": 2,
  "speaker_groups": 1,
  "channels": 6,
  "active_channels": 1,
  "cycling_sessions": 0
}
```

---

## Sessions (Channels)

### List All Sessions
```
GET /api/sessions
```

**Response:**
```json
[
  {
    "id": "abc123",
    "name": "Living Room",
    "theme_id": "uuid-here",
    "preset_id": "calm_evening",
    "volume": 75,
    "is_playing": true,
    "speakers": ["media_player.living_room"],
    "channel_id": 1
  }
]
```

### Create Session
```
POST /api/sessions
Content-Type: application/json

{
  "name": "My Session",
  "theme_id": "theme-uuid",
  "speakers": ["media_player.living_room", "media_player.kitchen"]
}
```

### Get Session
```
GET /api/sessions/{session_id}
```

### Update Session
```
PUT /api/sessions/{session_id}
Content-Type: application/json

{
  "name": "New Name",
  "theme_id": "new-theme-uuid",
  "preset_id": "intense_storm",
  "speakers": ["media_player.bedroom"]
}
```

### Delete Session
```
DELETE /api/sessions/{session_id}
```

### Play Session
```
POST /api/sessions/{session_id}/play
```

### Stop Session
```
POST /api/sessions/{session_id}/stop
```

### Set Session Volume
```
POST /api/sessions/{session_id}/volume
Content-Type: application/json

{
  "volume": 50
}
```

Volume range: 0-100

---

## Channels

### List All Channels
```
GET /api/channels
```

**Response:**
```json
[
  {
    "id": 1,
    "name": "Channel 1",
    "state": "playing",
    "current_theme": "tavern",
    "current_theme_name": "Tavern",
    "client_count": 2,
    "stream_path": "/stream/channel1"
  }
]
```

---

## Themes

### List All Themes
```
GET /api/themes
```

**Response:**
```json
[
  {
    "id": "uuid-here",
    "name": "Tavern",
    "folder": "Tavern",
    "total_tracks": 8,
    "enabled_tracks": 8,
    "url": "http://192.168.1.100:8008/stream/tavern",
    "is_favorite": true,
    "categories": ["Fantasy"],
    "icon": "🍺",
    "description": "A night at a medieval inn."
  }
]
```

### Get Theme Details
```
GET /api/themes/{theme_id}
```

### Refresh Themes
```
POST /api/themes/refresh
```
Rescans the audio folder for new/changed themes.

### Toggle Favorite
```
POST /api/themes/{theme_id}/favorite
```

### Export Theme
```
GET /api/themes/{theme_id}/export
```
Returns a zip file containing all theme files. Files linked from other themes are copied in as normal files of their group, and `links` is dropped, so the zip is complete on its own.

### Import Theme
```
POST /api/themes/import
Content-Type: multipart/form-data

file: <theme.zip>
```

---

### Upload Audio File
```
POST /api/themes/{theme_id}/upload
Content-Type: multipart/form-data

file: <sound.mp3>
group: Lute        (optional)
```
Supported: `.mp3`, `.wav`, `.flac`, `.ogg`. The optional `group` (form field or query parameter) puts the file in that group's folder, created if missing.

---

## Tracks

Field names and values are the stored ones. In the UI, `playback_mode` `continuous` is **Background**, `sparse` is **Intermittent**, `presence` is **Ebb & Flow**, and `auto` is **Auto**. The `presence` value is labelled **Interval**. `exclusive` is legacy: groups replace it.

A track in a group has a key of the form `Group/track`, for example `Lute/Lute song 1`.

### Get Theme Tracks
```
GET /api/themes/{theme_id}/tracks
```

**Response:**
```json
{
  "theme_id": "uuid-here",
  "theme_name": "Tavern",
  "short_file_threshold": 15.0,
  "tracks": [
    {
      "name": "fireplace_663",
      "presence": 1.0,
      "muted": false,
      "is_enabled": true,
      "duration_seconds": 16.2,
      "is_short_file": false,
      "volume": 1.0,
      "playback_mode": "auto",
      "seamless_loop": false,
      "exclusive": false,
      "group": null,
      "intrusion_group": false
    },
    {
      "name": "Weather/Rain",
      "muted": true,
      "group": "Weather",
      "intrusion_group": true,
      "linked": { "theme_id": "source-uuid", "theme_name": "Rainy Day", "track": "Rain", "missing": false }
    }
  ]
}
```

Each track has its `group` (or `null`) and `intrusion_group` (`true` when its group is in Intrusion mode). A linked track also has `linked`: the source theme's id and name, the source track key, and `missing`. Linked tracks whose source is gone are listed too, with `"missing": true`; they don't play.

### Set Track Presence
```
PUT /api/themes/{theme_id}/tracks/{track_name}/presence
Content-Type: application/json

{
  "presence": 0.5
}
```

### Set Track Volume
```
PUT /api/themes/{theme_id}/tracks/{track_name}/volume
Content-Type: application/json

{
  "volume": 0.8
}
```

### Set Track Muted
```
PUT /api/themes/{theme_id}/tracks/{track_name}/muted
Content-Type: application/json

{
  "muted": true
}
```

### Set Track Playback Mode
```
PUT /api/themes/{theme_id}/tracks/{track_name}/playback_mode
Content-Type: application/json

{
  "playback_mode": "sparse"
}
```

Options: `auto`, `continuous`, `sparse`, `presence`

### Set Track Seamless Loop
```
PUT /api/themes/{theme_id}/tracks/{track_name}/seamless_loop
Content-Type: application/json

{
  "seamless_loop": true
}
```

### Set Track Exclusive (legacy)
Kept for themes from before 1.5.0. Use groups instead. Ignored for tracks in a group.
```
PUT /api/themes/{theme_id}/tracks/{track_name}/exclusive
Content-Type: application/json

{
  "exclusive": true
}
```

### Reset All Tracks
```
POST /api/themes/{theme_id}/tracks/reset
```
Resets all tracks to default settings.

### Get Track Audio
```
GET /api/themes/{theme_id}/tracks/{track_name}/audio
```
Returns the audio file for browser preview. For a linked track, this is the source theme's file.

---

## Theme Groups

A group is a subfolder of the theme. Its `mode` sets how it plays:

| `mode` | UI name | Behavior |
|---|---|---|
| `intermittent` | Intermittent | Default (also when missing or unknown). One track at a time, with the gap between them. |
| `merry_go_round` | Merry-go-round | A continuous bed: each file crossfades into the next, picked at random. `crossfade` sets the overlap. |
| `intrusion` | Intrusion | Each track plays as its own settings say, like an ungrouped track. The group can hold files linked from other themes. |

Mode and crossfade are theme settings; presets never save them.

### List Theme Groups
```
GET /api/themes/{theme_id}/groups
```

**Response:**
```json
{
  "groups": [
    {
      "name": "Lute",
      "settings": { "volume": 0.8, "presence": 0.5, "muted": false, "gap_min": 60, "gap_max": 240 },
      "tracks": ["Lute/Lute song 1", "Lute/Lute song 2"],
      "intrusion": false,
      "links": []
    },
    {
      "name": "Weather",
      "settings": { "mode": "intrusion" },
      "tracks": ["Weather/Rain"],
      "intrusion": true,
      "links": [{ "key": "Weather/Rain", "theme_id": "source-uuid", "theme_name": "Rainy Day", "track": "Rain", "missing": false }]
    }
  ]
}
```
Groups are sorted by name. `settings` is as saved: no `mode` means Intermittent. `tracks` includes linked tracks. A group that holds links is listed even without its folder.

### Update Theme Group
```
PUT /api/themes/{theme_id}/groups/{group}
Content-Type: application/json

{
  "volume": 0.8,
  "presence": 0.5,
  "muted": false,
  "gap_min": 60,
  "gap_max": 240,
  "mode": "merry_go_round",
  "crossfade": 12
}
```
Any of the keys. `volume` and `presence` (0-1) scale every track in the group. `gap_min` and `gap_max` are seconds of rest after any track in the group finishes. `mode` is `"intermittent"`, `"merry_go_round"` or `"intrusion"`; anything else gives `400`. `crossfade` is seconds of overlap for a Merry-go-round (default 10, clamped 1-60). `null` removes a setting. Other keys give `400`; a group that is not a folder group gives `404`.

A group that holds linked files can't leave Intrusion mode (`409`) unless the body also has `"remove_links": true`. Then its links are removed first, with their settings and preset entries (never a file), and the answer lists them in `removed_links`. A `remove_links` that is not a boolean gives `400`.

Setting `"mode": "intrusion"` creates the group folder if it is missing. Changes apply live to playing channels.

### Create Theme Group
```
POST /api/themes/{theme_id}/groups
Content-Type: application/json

{
  "name": "Lute"
}
```
Makes an empty group folder. Returns `201` with `{"name": ...}`.

### Rename Theme Group
```
POST /api/themes/{theme_id}/groups/{group}/rename
Content-Type: application/json

{
  "name": "Bard"
}
```
Track keys follow in the theme's settings and presets.

### Delete Theme Group
```
DELETE /api/themes/{theme_id}/groups/{group}
```
The group's audio files move back to the top of the theme and keep their settings. Audio files are never deleted.

### Move Track
```
POST /api/themes/{theme_id}/tracks/{track_name}/move
Content-Type: application/json

{
  "group": "Lute"
}
```
Moves a track into a group (created if missing). `{"group": null}` moves it back to the top of the theme. `group` is required.

A linked track can only move into another Intrusion group. It is re-keyed `"<group>/<name>"` (`" (2)"` on a clash), and its settings and preset values move with it. Into a group not in Intrusion mode, or to the top level, gives `409`: copy it in instead.

---

## Linked Files (Intrusions)

An Intrusion group can hold files linked from other themes. A linked file plays from its own theme's folder; nothing is copied. Adding, moving, copying in or removing links rebuilds the theme at once, and playing channels follow.

### List a Source Theme's Tracks
```
GET /api/themes/{theme_id}/links/source/{source_id}
```
The source theme's tracks for a picker, read-only.

**Response:**
```json
{
  "theme_id": "uuid-here",
  "source": { "id": "source-uuid", "name": "Rainy Day" },
  "same_theme": false,
  "tracks": [
    {
      "id": "Rain",
      "name": "Rain",
      "display_name": "Rain",
      "group": null,
      "duration_seconds": 182.4,
      "preview_url": "/api/themes/source-uuid/tracks/Rain/audio",
      "linked_as": null
    }
  ]
}
```
`preview_url` is the source theme's track audio (prefix the app's base path). `linked_as` is the key the track is already linked as in `theme_id`, or `null`.

### Link Files
```
POST /api/themes/{theme_id}/links
Content-Type: application/json

{
  "theme": "source-uuid",
  "tracks": ["Rain"],
  "group": "Weather"
}
```
Returns `201` with `{"links": [{"key": "Weather/Rain", "theme": "source-uuid", "track": "Rain", "added": true}]}`. `added` is `false` when the track was already linked into that group. New links start muted, with the source track's other settings. `400` for a bad body, a group not in Intrusion mode, or the theme itself as source; `404` for an unknown theme, group or track.

### Remove a Link
```
DELETE /api/themes/{theme_id}/links/{key}
```
Removes the link with its settings and preset entries. Never deletes a file. `404` if `key` is not a link.

### Copy a Linked File In
```
POST /api/themes/{theme_id}/links/{key}/copy-in
Content-Type: application/json

{
  "group": "Ambience"
}
```
Copies the source file (never moves it) into the group's folder, or the theme folder for `{"group": null}`, renamed `"x (2)"` on a clash. The link is removed and the track's settings and preset values move to its new key. Returns `{"track": "<new key>"}`. `400` without `group`; `404` if it is not a link or the group is unknown; `409` when the source file is missing.

---

## Presets

### List Theme Presets
```
GET /api/themes/{theme_id}/presets
```

**Response:**
```json
{
  "theme_id": "uuid-here",
  "presets": [
    { "id": "rain", "name": "Rain", "is_default": false, "track_count": 6, "has_intrusion": true }
  ],
  "default_has_intrusion": false
}
```
`has_intrusion` is `true` when the preset, over the theme's own settings, turns on at least one playable track of an Intrusion group (and that group is not muted). `default_has_intrusion` is the same test on the theme's own settings, with no preset. The UI uses them for the ⚭ mark; playback doesn't read them.

### Create Preset
```
POST /api/themes/{theme_id}/presets
Content-Type: application/json

{
  "name": "My Preset"
}
```

### Load Preset
```
POST /api/themes/{theme_id}/presets/{preset_id}/load
```

### Update Preset
```
PUT /api/themes/{theme_id}/presets/{preset_id}
```
Saves current track settings to the preset.

### Delete Preset
```
DELETE /api/themes/{theme_id}/presets/{preset_id}
```

### Set Default Preset
```
POST /api/themes/{theme_id}/presets/{preset_id}/default
```

### Export Preset
```
GET /api/themes/{theme_id}/presets/{preset_id}/export
```
Returns preset as JSON file.

### Import Preset
```
POST /api/themes/{theme_id}/presets/import
Content-Type: multipart/form-data

file: <preset.json>
```

---

## Speakers

### List Speakers
```
GET /api/speakers
```

### Get Speaker Hierarchy
```
GET /api/speakers/hierarchy
```
Returns speakers organized by floor and area.

### Refresh Speakers
```
POST /api/speakers/refresh
```

---

## Speaker Groups

### List Groups
```
GET /api/speaker-groups
```

### Create Group
```
POST /api/speaker-groups
Content-Type: application/json

{
  "name": "Downstairs",
  "speakers": ["media_player.living_room", "media_player.kitchen"]
}
```

### Update Group
```
PUT /api/speaker-groups/{group_id}
Content-Type: application/json

{
  "name": "New Name",
  "speakers": [...]
}
```

### Delete Group
```
DELETE /api/speaker-groups/{group_id}
```

---

## Home Assistant Automation Examples

### Start a Session
```yaml
service: rest_command.sonorium_play
data:
  session_id: "your-session-id"
```

First, create the REST command in configuration.yaml:
```yaml
rest_command:
  sonorium_play:
    url: "http://192.168.1.100:8008/api/sessions/{{ session_id }}/play"
    method: POST
```

### Change Theme
```yaml
rest_command:
  sonorium_set_theme:
    url: "http://192.168.1.100:8008/api/sessions/{{ session_id }}"
    method: PUT
    content_type: "application/json"
    payload: '{"theme_id": "{{ theme_id }}"}'
```

### Adjust Volume
```yaml
rest_command:
  sonorium_volume:
    url: "http://192.168.1.100:8008/api/sessions/{{ session_id }}/volume"
    method: POST
    content_type: "application/json"
    payload: '{"volume": {{ volume }}}'
```
