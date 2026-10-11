# API Reference

Sonorium provides a REST API for automation and integration. All endpoints are accessible at `http://YOUR_HA_IP:8008/api/`.

## Authentication (next release)

From the next release, once **Require login** is on, an API call from a script or device needs a key, sent as `Authorization: Bearer <key>` or `X-Sonorium-Token: <key>`. Keys are made on **Settings → Keys** and allow only the items checked on them. Audio streams (`/stream/...`) stay open. See [Keys](Sign-in-and-Users#keys) and [docs/AUTH.md](https://github.com/synssins/sonorium/blob/main/docs/AUTH.md).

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
  "playlist_sessions": 0
}
```
`playlist_sessions` is the number of channels playing a playlist.

---

## Channels (`/api/sessions`)

The channels you create on the Channels page. (Inside Sonorium a channel is called a session, hence the path.)

### List All Channels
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

### Create Channel
```
POST /api/sessions
Content-Type: application/json

{
  "name": "My Session",
  "theme_id": "theme-uuid",
  "speakers": ["media_player.living_room", "media_player.kitchen"]
}
```

### Get Channel
```
GET /api/sessions/{session_id}
```

### Update Channel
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

### Delete Channel
```
DELETE /api/sessions/{session_id}
```

### Play Channel
```
POST /api/sessions/{session_id}/play
```

### Stop Channel
```
POST /api/sessions/{session_id}/stop
```

### Set Channel Volume
```
POST /api/sessions/{session_id}/volume
Content-Type: application/json

{
  "volume": 50
}
```

Volume range: 0-100

### Next
```
POST /api/sessions/{session_id}/next
```
Skips to the playlist's next entry, or, with no playlist, the sequence's next preset. `409` when nothing is running or the channel is stopped.

### Mute the Speakers
```
PUT /api/sessions/{session_id}/speakers-muted
Content-Type: application/json

{
  "muted": true
}
```
Silences the sound sent to the speakers, on any kind of speaker. A browser listening keeps hearing it.

### Listen in a Browser
```
POST /api/sessions/{session_id}/listen
DELETE /api/sessions/{session_id}/listen
```
`POST` returns `{"channel_id": 1, "stream_path": "/stream/channel1"}`; play `stream_path` with `?local=1` in the browser. The mix starts even when the speakers are stopped, and runs until no browser listens. `DELETE` says the browser stopped listening. Play and Stop stay the speakers'.

---

## Sequences and Playlists

A **sequence** plays some of a theme's presets in the order you choose, gliding from one to the next. A **playlist** plays themes one after another on a channel. See [Sequences and Playlists](Sequences-and-Playlists) for how they work.

### Start a Sequence on a Channel
A sequence is picked like a preset: its preset id is `seq:<sequence_id>`.
```
PUT /api/sessions/{session_id}
Content-Type: application/json

{
  "preset_id": "seq:gentle_storm"
}
```
This runs the sequence from its first preset. Picking a normal preset (or `""`) stops it. `POST /api/sessions` takes the same `preset_id`.

Also:
- `POST /api/sessions/{session_id}/sequence` with `{"sequence_id": "..."}` runs a sequence of the channel's theme.
- `DELETE /api/sessions/{session_id}/sequence` stops the sequence; the channel stays on its preset.

### Play a Playlist on a Channel
```
PUT /api/sessions/{session_id}/playlist
Content-Type: application/json

{
  "playlist_id": "1a2b3c4d"
}
```
Plays the playlist from its first entry. `DELETE /api/sessions/{session_id}/playlist` stops it; the channel keeps its theme.

On a stopped channel, a sequence or playlist is only set: it starts when the channel plays.

### Playback Status
```
GET /api/sessions/{session_id}/playback
```

**Response:**
```json
{
  "sequence": {"id": "gentle_storm", "name": "Gentle storm", "running": true, "single_pass": false, "step": 2, "steps": 3,
               "at_end": "reverse", "current_preset_id": "rain", "current_preset_name": "Rain",
               "next_change_at": "2026-10-10T21:14:03+00:00", "seconds_until_change": 412},
  "playlist": {"id": "1a2b3c4d", "name": "Evening", "running": true, "entry_index": 1, "position": 1,
               "entries": 3, "theme_id": "a93e...", "theme_name": "Storm",
               "next_change_at": "2026-10-10T21:40:00+00:00", "seconds_until_change": 1969}
}
```
`running` is false while the channel is stopped. `GET /api/sessions` and `GET /api/sessions/{session_id}` include the same `sequence` and `playlist` objects, plus `sequence_id`, `playlist_id` and `preset_choice` (what the preset menu shows: `seq:<sequence_id>` while a sequence is set, else `preset_id`).

### A Theme's Sequences
| Method | Path | Body / result |
|---|---|---|
| GET | `/api/themes/{theme_id}/sequences` | `{theme_id, sequence_defaults, sequences: [...]}` |
| POST | `/api/themes/{theme_id}/sequences` | `{name, presets, at_end?, hold_min?, hold_max?, ramp?}`: `201`, the sequence |
| GET | `/api/themes/{theme_id}/sequences/{sequence_id}` | the sequence |
| PUT | `/api/themes/{theme_id}/sequences/{sequence_id}` | any of the fields; only those change |
| DELETE | `/api/themes/{theme_id}/sequences/{sequence_id}` | `{status, sequence_id, stopped_on: [session ids]}` |
| GET | `/api/themes/{theme_id}/sequence_defaults` | `{theme_id, hold_min, hold_max, ramp}` |
| PUT | `/api/themes/{theme_id}/sequence_defaults` | any of `hold_min`, `hold_max`, `ramp` |

`presets` is the list of preset ids in order. `hold_min` and `hold_max` are the time on each preset, `ramp` the glide to the next (seconds). `at_end` is what happens after the last preset: play the list backwards, start again, or stop on the last one.

### Playlists
| Method | Path | Body / result |
|---|---|---|
| GET | `/api/playlists` | `{playlists: [...]}` |
| POST | `/api/playlists` | `{name, entries, order?, repeat?, play_min?, play_max?, fit_sequences?}`: `201`, the playlist with its `id` |
| GET | `/api/playlists/{playlist_id}` | the playlist |
| PUT | `/api/playlists/{playlist_id}` | any of the fields; only those change |
| DELETE | `/api/playlists/{playlist_id}` | `{status, playlist_id, stopped_on: [session ids]}` |

```json
{
  "name": "Evening",
  "entries": [
    {"theme_id": "6f1c...", "preset_id": "slow_night", "sequence_id": null},
    {"theme_id": "a93e...", "preset_id": null, "sequence_id": "gentle_storm"},
    {"theme_id": "0b7d...", "preset_id": null, "sequence_id": null}
  ],
  "order": "in_order",
  "repeat": true,
  "play_min": 1800,
  "play_max": 3600,
  "fit_sequences": false
}
```

| Field | Meaning |
|---|---|
| `entries` | Each entry is a theme, plus at most one of its presets or sequences. With neither, the theme's default preset plays. |
| `play_min`, `play_max` | Seconds. Every entry plays for a random time in this range, drawn fresh each time. Default 1800-3600. |
| `fit_sequences` | `false` (default): a sequence entry plays one full pass of its sequence, however long that takes. `true`: it plays for the playlist's time like any other entry. |
| `order` | `in_order` or `shuffle`. |
| `repeat` | `true` starts a new round at the end; `false` stops the channel after the last entry. |

The full detail is in [docs/PLAYBACK.md](https://github.com/synssins/sonorium/blob/main/docs/PLAYBACK.md).

---

## Audio streams (`/api/channels`)

Each playing channel streams its sound through one of a fixed number of audio streams (6 by default). This lists them.

### List all audio streams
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

Field names and values are the stored ones. In the UI, `playback_mode` `continuous` is **Background**, `sparse` is **Intermittent**, `presence` is **Ebb & Flow**, and `unassigned` is **Unassigned** (not played). The `presence` value is labelled **Interval** for Intermittent and **Duration** for Ebb & Flow. `exclusive` is legacy: groups replace it.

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
      "playback_mode": "continuous",
      "seamless_loop": false,
      "exclusive": false,
      "group": null
    },
    {
      "name": "Weather/Rain",
      "muted": true,
      "group": "Weather",
      "linked": { "theme_id": "source-uuid", "theme_name": "Rainy Day", "track": "Rain", "missing": false }
    }
  ]
}
```

Each track has its `group` (or `null`). A linked track also has `linked`: the source theme's id and name, the source track key, and `missing`. Linked tracks whose source is gone are listed too, with `"missing": true`; they don't play.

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

Options: `unassigned`, `continuous`, `sparse`, `presence`. A track in a group plays its group's way whatever its own mode.

### Set Track Fades
```
PUT /api/themes/{theme_id}/tracks/{track_name}/fades
Content-Type: application/json

{
  "fade_in": 2,
  "fade_out": 4
}
```
The file's own Fade in and Fade out, in seconds. They apply every time the file starts or ends, including each loop. `0` is off. Either may be left out.

### Set Track Ebb & Flow Settings
```
PUT /api/themes/{theme_id}/tracks/{track_name}/ebb
Content-Type: application/json

{
  "volume_low": 0.2,
  "rise": 0.7,
  "pause_between": true,
  "pause_min": 30,
  "pause_max": 600
}
```
Any of the keys. `volume_low` is the lower knob of the Volume slider (`volume` is the upper one); the level moves between them. `rise` is 0 (Gradual) to 1 (Sudden). `pause_between` plays the file once, then pauses for a random time between `pause_min` and `pause_max` seconds. Playing channels follow at once.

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
| `intermittent` | Intermittent group (Intermittent section) | Default (also when missing or unknown). One track at a time, with the gap between them. |
| `merry_go_round` | Merry-go-round (Background section) | A continuous bed: each file crossfades into the next, picked at random. `crossfade` sets the overlap. |
| `ebb_flow` | Ebb & Flow group (Ebb & Flow section) | Every file plays at once, each between its own minimum and maximum volume. |

Intrusion groups are retired: themes are converted once when 1.6.1 loads them, and the API no longer accepts `"intrusion"`.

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
      "links": []
    },
    {
      "name": "Weather",
      "settings": { "mode": "ebb_flow", "pause_between": true },
      "tracks": ["Weather/Rain"],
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
Any of the keys. `volume` and `presence` (0-1) scale every track in the group. `gap_min` and `gap_max` are seconds of rest after any track in the group finishes. `mode` is `"intermittent"`, `"merry_go_round"` or `"ebb_flow"`; anything else gives `400`. `crossfade` is seconds of overlap for a Merry-go-round (default 10, clamped 1-60). `pause_between` (Ebb & Flow groups) makes every file pause between plays, at staggered times, so at least one is always playing. `rise` (0-1) sets the same Rise for every file of an Ebb & Flow group. `null` removes a setting. Other keys give `400`; a group that is not a folder group gives `404`.

A group's linked files stay in it whatever its mode. Changes apply live to playing channels.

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

A linked track can move into any group, or to the top level with `{"group": null}`. Only its key changes (`"<group>/<name>"`, `" (2)"` on a clash); no file moves, and its settings, preset values and sequence entries move with it.

---

## Linked Files (Files from Another Theme)

A theme can use files linked from other themes. A linked file plays from its own theme's folder; nothing is copied. It is an ordinary track: it can sit in any section or group. Adding, moving, copying in or removing links rebuilds the theme at once, and playing channels follow.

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
Returns `201` with `{"links": [{"key": "Weather/Rain", "theme": "source-uuid", "track": "Rain", "added": true}]}`. `added` is `false` when the track was already linked there. `group` is optional: without it (or `null`) the files are linked ungrouped and start in **Unassigned**. New links start muted, with the source track's other settings. `400` for a bad body or the theme itself as source; `404` for an unknown theme, group or track.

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
  "default_has_intrusion": false,
  "sequences": [
    { "id": "gentle_storm", "name": "Gentle storm", "choice": "seq:gentle_storm", "has_intrusion": false }
  ]
}
```
`has_intrusion` is `true` when the preset turns on at least one file linked from another theme. `default_has_intrusion` is the same test on the theme's own settings, with no preset. The UI uses them for the ⚭ mark; playback doesn't read them. `sequences` lists the theme's sequences (shortened here), each with `choice`, the preset id that picks it.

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

### Start a Channel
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
