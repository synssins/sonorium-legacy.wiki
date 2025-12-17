# Track Settings

The Track Mixer lets you customize how each audio file plays within a theme. This is where you create realistic, dynamic soundscapes instead of repetitive loops.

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

**What it does:** Controls how often a track appears in the mix. This is different from volume—presence determines *when* the track plays, not *how loud* it is when playing.

**Range:** 0% to 100%

### How Presence Works

Think of presence as "how much of the time is this sound audible?"

| Presence | Behavior |
|----------|----------|
| **100%** | Always present—the track never fades out |
| **70-90%** | Mostly present with occasional brief fades |
| **40-60%** | Present about half the time, creating noticeable variation |
| **10-30%** | Occasional appearances—mostly quiet with periodic sound |
| **0%** | Never plays |

### Why Presence Matters for Realism

In real life, sounds don't play at constant intensity. Rain gets heavier and lighter. Wind comes in gusts. Birds call sporadically, not continuously. Presence lets you recreate this natural variation.

**Example: Making Rain Feel Real**

A single rain recording played at 100% presence sounds artificial—real rain fluctuates. Instead:

- Set rain to **80% presence**: The rain fades in and out subtly, like real rainfall intensity changing
- Set heavy rain burst to **30% presence**: Occasional heavy downpours come and go
- The result: Your rain soundscape breathes and changes, feeling like weather rather than a loop

### Presence + Playback Mode

Presence works differently depending on the track's playback mode:

| Mode | What Presence Controls |
|------|------------------------|
| **Continuous** | How often the track fades down briefly |
| **Sparse** | How long to wait between plays (lower = longer waits) |
| **Presence** | How much time the track spends audible vs. silent |

---

## Playback Mode

**What it does:** Determines how a track loops and behaves over time.

### Auto (Recommended Default)

Sonorium automatically chooses the best behavior based on file length:
- **Long files (>15 seconds):** Continuous looping with crossfade
- **Short files (<15 seconds):** Sparse playback to avoid repetition

Auto mode works well for most tracks. Only change it if you want specific behavior.

---

### Continuous

**What it does:** The track loops forever with smooth crossfade transitions between the end and beginning.

**Best for:**
- Background ambience that should always be present (rain, wind, flowing water, HVAC hum)
- Music or drones
- Long atmospheric recordings

**How it sounds:** A steady, constant layer of sound. The crossfade ensures you don't hear a jarring "restart" when the audio loops.

**Example uses:**
- `steady_rain.mp3` - Constant rain backdrop
- `ocean_waves.mp3` - Continuous wave sounds
- `forest_ambience.mp3` - Background forest atmosphere
- `cafe_chatter.mp3` - Constant crowd murmur

---

### Sparse

**What it does:** The track plays once at full volume, then waits before playing again. The wait time depends on the Presence setting.

**Best for:**
- Short sound effects that would be annoying if they looped constantly
- Occasional accents and punctuation sounds
- Any sound that happens intermittently in real life

**How the timing works:**

| Presence | Approximate Wait Between Plays |
|----------|-------------------------------|
| 100% | ~3 minutes |
| 50% | ~15 minutes |
| 10% | ~27 minutes |

*Note: Actual timing varies by ±30% to feel more natural*

**Example uses:**
- `thunder_crack.mp3` at 20% presence - Occasional thunder, not constant
- `bird_call.mp3` at 40% presence - Birds chirp now and then
- `door_creak.mp3` at 15% presence - Rare creaky door in a haunted house theme
- `horse_whinny.mp3` at 25% presence - Occasional horse sounds in a stable theme

**Why sparse mode exists:** A 3-second bird call looping every 3 seconds sounds ridiculous. Sparse mode lets short sounds appear naturally without overwhelming the mix.

---

### Presence Mode

**What it does:** The track smoothly fades in and out over time, creating a dynamic, breathing atmosphere. Unlike Sparse mode (which plays once and stops), Presence mode keeps the audio playing while audible—it just smoothly adjusts whether you can hear it.

**Best for:**
- Sounds that should come and go gradually
- Creating the feeling of changing conditions (weather, time of day)
- Adding movement and life to static soundscapes

**How it creates realism:**

Think about how rain sounds in real life. It doesn't instantly start and stop—intensity builds and fades. Wind gusts, grows stronger, then calms. Presence mode recreates this natural ebb and flow.

**The fade cycle:**
1. Track fades in smoothly over several seconds
2. Plays at full volume for a while
3. Fades out smoothly
4. Stays silent for a period
5. Fades back in again
6. Cycle repeats with randomized timing

**Presence setting controls the balance:**
- **High presence (80-100%):** Mostly audible, brief quiet periods
- **Medium presence (40-60%):** Equal time audible and silent
- **Low presence (10-30%):** Mostly silent, occasional appearances

### Real-World Examples

**Example 1: Dynamic Rainstorm**

Instead of constant rain:
- `rain_light.mp3` - Continuous at 100% (always present as base layer)
- `rain_heavy.mp3` - **Presence mode at 40%** (heavy rain fades in and out)
- `rain_on_window.mp3` - **Presence mode at 60%** (close rain sounds come and go)

Result: The rain intensity naturally varies. Sometimes it's light, sometimes heavy downpours fade in, then ease off. Feels like real weather.

**Example 2: Forest at Dawn**

- `forest_base.mp3` - Continuous at 100% (constant ambient)
- `morning_birds.mp3` - **Presence mode at 70%** (bird chorus ebbs and flows)
- `wind_through_leaves.mp3` - **Presence mode at 50%** (wind gusts come and go)
- `distant_owl.mp3` - Sparse at 15% (occasional owl call)

Result: The forest feels alive. Birds don't sing constantly—their chorus swells and fades naturally. Wind moves through in gusts rather than blowing steadily.

**Example 3: Coffee Shop**

- `cafe_ambience.mp3` - Continuous at 100% (constant crowd murmur)
- `espresso_machine.mp3` - Sparse at 30% (occasional coffee being made)
- `nearby_conversation.mp3` - **Presence mode at 40%** (conversation drifts in and out of earshot)
- `cup_clinking.mp3` - Sparse at 25% (occasional dish sounds)

Result: The coffee shop feels dynamic. Conversations naturally fade in as people sit nearby, then fade as they leave or you tune them out.

---

## Gapless Loop

**What it does:** When enabled, the track loops without any crossfade blending—the end connects directly to the start.

**When to use it:**
- **Enabled:** For audio files specifically designed to loop perfectly (the waveform at the end matches the start exactly)
- **Disabled:** For most files—Sonorium's crossfade creates smooth transitions

**Common uses:**
- Music loops created in a DAW with precise loop points
- Game audio assets designed for seamless looping
- Synthesized drones with matching start/end

**Tip:** If you hear a "pop" or click at the loop point with Gapless enabled, disable it and let Sonorium's crossfade smooth the transition instead.

---

## Exclusive

**What it does:** Prevents this track from playing at the same time as other tracks also marked Exclusive. Only one Exclusive track plays at a time—others wait their turn.

**How it works:**
1. When an Exclusive track starts playing, all other Exclusive tracks stay silent
2. Once the playing track finishes, there's a 30-second cooldown
3. Then another Exclusive track can begin (chosen randomly)
4. Non-Exclusive tracks (background ambience) continue playing normally throughout

**When to use it:**
- Multiple distinct sounds that would clash if played together
- Featured sounds that need space to be heard clearly
- Musical elements that should never overlap

### Example: Medieval Tavern

Your tavern theme has three different lute melodies:
- `lute_greensleeves.mp3` - Marked Exclusive
- `lute_folk_song.mp3` - Marked Exclusive
- `lute_ballad.mp3` - Marked Exclusive

And background sounds:
- `pub_chatter.mp3` - NOT Exclusive (plays continuously)
- `fireplace.mp3` - NOT Exclusive (plays continuously)
- `door_opening.mp3` - NOT Exclusive, Sparse mode

**What happens:** The pub chatter and fireplace play constantly. Occasionally, one lute song plays. When it ends, there's a pause, then maybe a different lute song plays. You never hear two lute songs at once—that would sound like two musicians playing over each other.

### Why the randomization matters

Exclusive tracks use randomized timers with ±30% variation. This means:
- Tracks don't play in the same predictable order
- The gap between songs varies naturally
- The mix feels organic, not programmed

---

## Mute Toggle

**What it does:** Completely silences a track without removing it from the theme.

**When to use it:**
- Quickly disable a track you don't want right now
- A/B test your mix with and without certain sounds
- Temporarily silence a sound without losing its settings

**Tip:** Muted tracks stay in the theme with all their settings preserved. Use mute instead of deleting if you might want the sound later.

---

## Short File Threshold

**What it does:** Files shorter than this duration automatically use Sparse playback in Auto mode.

**Default:** 15 seconds

**Where to find it:** In the theme's metadata settings (not per-track)

**How to adjust:**
1. Edit the theme
2. Look for "Short File Threshold" in the theme settings
3. Increase it if longer sounds are repeating too often
4. Decrease it if short sounds aren't playing enough

**Example:** If you have a 20-second bird song that's looping annoyingly, increase the threshold to 25 seconds so Auto mode treats it as a short file and uses Sparse playback instead.

---

## Saving Your Settings

Track settings save automatically when you:
- Move a slider
- Toggle a checkbox
- Change a dropdown

Changes apply immediately to any playing channels using that theme.

### Creating Presets

If you've customized a theme and want to save your settings for later:
1. Click **Save Preset** in the track mixer
2. Give it a descriptive name (e.g., "Calm Morning", "Intense Storm", "Sleep Mode")
3. Access presets anytime from the theme editor or channel card

See the [Presets](Presets) page for more details.

---

## Recipe: Building a Realistic Soundscape

Here's a step-by-step approach to creating natural-sounding ambience:

### 1. Start with a base layer
Choose 1-2 continuous sounds that establish the environment:
- Forest: constant forest ambience, flowing stream
- Beach: ocean waves, distant seagulls
- City: traffic hum, distant sirens

Set these to **Continuous mode at 100% presence**.

### 2. Add dynamic layers
Choose 2-3 sounds that should come and go:
- Forest: wind through leaves, bird chorus
- Beach: wind gusts, closer wave crashes
- City: car horns, people walking by

Set these to **Presence mode at 40-70% presence**.

### 3. Add occasional accents
Choose 1-3 short sounds that punctuate the atmosphere:
- Forest: specific bird calls, branch crack
- Beach: seagull cry, distant boat horn
- City: dog bark, bicycle bell

Set these to **Sparse mode at 15-40% presence**.

### 4. Consider exclusive sounds
If you have multiple similar accents (different bird calls, various car horns), mark them Exclusive so they don't pile up.

### 5. Balance volumes
Play the mix and adjust volumes so no single sound dominates unless intentional. Background layers should support, not compete with, accent sounds.

### 6. Save as preset
Once you're happy, save as a preset. Then try creating variations:
- "Daytime" vs "Nighttime" (different bird sounds enabled)
- "Calm" vs "Stormy" (different presence levels)
- "Focused" vs "Immersive" (fewer vs more accent sounds)
