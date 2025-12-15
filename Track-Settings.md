# Track Settings

The Track Mixer lets you customize how each audio file plays within a theme. Access it by clicking the **Edit** button on any theme.

## Opening the Track Mixer

1. Go to the **Themes** page
2. Find your theme and click the **Edit** (pencil) button
3. Scroll down to see all tracks in the theme

Each track has several settings you can adjust.

---

## Volume

**What it does:** Controls how loud a track is relative to other tracks in the theme.

**Range:** 0% to 100%

**How to use it:**
- Lower the volume of dominant sounds (like loud rain) to let subtle sounds (like distant birds) come through
- Raise the volume of quiet tracks that get lost in the mix
- Set to 0% to completely silence a track (or use the Mute toggle)

**Example:** In a forest theme, you might set "waterfall.mp3" to 40% volume so it doesn't overpower the birdsong.

---

## Presence

**What it does:** Controls how often a track plays—not how loud it is. Think of it as "how frequently does this sound appear in the mix?"

**Range:** 0% to 100%

**How it works:**
- **100%** = Track plays continuously, always present
- **50%** = Track plays about half the time, fading in and out
- **10%** = Track plays occasionally, mostly silent
- **0%** = Track never plays

**How to use it:**
- Keep ambient background sounds (rain, wind) at high presence (80-100%)
- Set occasional sounds (thunder, bird calls) to lower presence (10-40%)
- Creates variety without repetition—the mix sounds different each time

**Example:** In a thunderstorm theme:
- `rain.mp3` at 100% presence (always playing)
- `thunder.mp3` at 20% presence (occasional rumbles)
- `wind.mp3` at 70% presence (comes and goes naturally)

---

## Playback Mode

**What it does:** Determines how a track loops and behaves.

### Auto (Recommended)
The default mode. Sonorium automatically chooses the best behavior based on file length:
- Long files (>15 seconds): Continuous looping with crossfade
- Short files (<15 seconds): Sparse playback to avoid annoying repetition

### Continuous
Track loops continuously with seamless crossfade blending. Best for:
- Background ambience (rain, wind, water)
- Music or drones
- Any sound that should always be present

### Sparse
Track plays once, then waits before playing again. The wait time is influenced by the Presence setting. Best for:
- Short sound effects (door creaks, bird calls)
- Occasional accents (thunder claps, animal sounds)
- Any sound that would be annoying if it looped constantly

**How sparse timing works:**
- Higher presence = shorter wait between plays
- Lower presence = longer wait between plays
- Wait times range from ~30 seconds to several minutes

### Presence
Track fades in and out based on the Presence slider. Unlike Sparse mode, the track plays continuously when "present" rather than just once. Best for:
- Sounds you want to come and go smoothly
- Layered atmospheres that shift over time

---

## Seamless Loop

**What it does:** When enabled, disables crossfade blending at loop points.

**When to use it:**
- **Enabled (On):** For audio files that were designed to loop perfectly (the end matches the start exactly)
- **Disabled (Off):** For most files—Sonorium's crossfade creates smooth transitions

**Tip:** If you hear a "pop" or click at the loop point, try disabling seamless loop to let Sonorium crossfade the transition.

---

## Exclusive

**What it does:** When this track plays, it temporarily silences other tracks (except those also marked as exclusive).

**When to use it:**
- Feature tracks that should stand alone (a musical phrase, a voice)
- Dramatic moments (a loud thunder crack that should be heard clearly)
- Any sound that would clash with the background

**Example:** In a tavern theme, you might mark "lute_song.mp3" as exclusive so when the bard plays, the background chatter fades out.

---

## Mute Toggle

**What it does:** Completely silences a track without removing it from the theme.

**When to use it:**
- Quickly disable a track you don't want right now
- A/B test the mix with and without certain sounds
- Temporarily silence a sound without losing its settings

**Tip:** Muted tracks still count toward the theme—they're just silent. Use this instead of deleting files if you might want the sound later.

---

## Short File Threshold

**What it does:** Files shorter than this duration are automatically treated as "short files" and use sparse playback in Auto mode.

**Default:** 15 seconds

**Where to find it:** In the theme's metadata settings (not per-track)

**How to adjust:**
1. Edit the theme
2. Look for "Short File Threshold" setting
3. Increase it if longer sounds are repeating too much
4. Decrease it if short sounds aren't playing often enough

---

## Saving Your Settings

Track settings are saved automatically when you:
- Move a slider
- Toggle a checkbox
- Change a dropdown

Changes apply immediately to any playing channels using that theme.

### Creating Presets

If you've customized a theme and want to save your settings:
1. Click **Save Preset** in the track mixer
2. Give it a name (e.g., "Calm Version", "Intense Storm")
3. Access presets anytime from the theme or channel card

See the [Presets](Presets) page for more details.

---

## Tips for Great Mixes

1. **Start with Auto mode** - It handles most situations well
2. **Use Presence for variety** - A mix where everything plays at 100% gets boring fast
3. **Lower the volume of loud tracks** - Let the subtle sounds shine through
4. **Mark short sounds as Sparse** - Prevents annoying repetition
5. **Experiment with Exclusive** - Great for featured sounds that deserve attention
6. **Save presets** - Create variations like "Work Mode" (no distracting sounds) and "Relaxation" (full atmosphere)
