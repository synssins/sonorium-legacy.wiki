# Track Settings

The Theme Editor lets you customize how each audio file plays within a theme. This is where you create realistic, dynamic soundscapes instead of repetitive loops.

## Opening the Theme Editor

1. Go to the **Themes** page
2. Find your theme and click **Edit**
3. Every track is in one table with its mode, volume, interval and mute

A theme is a set of tracks (sound files) mixed together. Each track has a **mode**, a **volume** and an **interval**. The **?** button in the editor explains modes, groups and saving.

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

## Interval

**What it does:** Controls how often a track is heard in the mix. This is different from volume: interval sets *when* the track plays, not *how loud* it is. (Before 1.5.0 this was called Presence or "How often".)

**Range:** 0% to 100%

### How Interval Works

For an Ebb & Flow track, think of interval as "how much of the time is this sound audible?"

| Interval | Behavior |
|----------|----------|
| **100%** | Always present—the track never fades out |
| **70-90%** | Mostly present with occasional brief fades |
| **40-60%** | Present about half the time, creating noticeable variation |
| **10-30%** | Occasional appearances—mostly quiet with periodic sound |
| **0%** | Never plays |

### Why Interval Matters for Realism

In real life, sounds don't play at constant intensity. Rain gets heavier and lighter. Wind comes in gusts. Birds call sporadically, not continuously. Interval lets you recreate this natural variation.

**Example: Making Rain Feel Real**

A single rain recording played at 100% sounds artificial; real rain fluctuates. Instead:

- Set rain to **Ebb & Flow at 80% Interval**: the rain fades in and out subtly, like real rainfall intensity changing
- Set a heavy rain burst to **Ebb & Flow at 30% Interval**: occasional heavy downpours come and go
- The result: Your rain soundscape breathes and changes, feeling like weather rather than a loop

### Interval + Playback Mode

Interval works differently depending on the track's mode:

| Mode | What Interval Controls |
|------|------------------------|
| **Background** | Nothing; it plays all the time |
| **Intermittent** | How long to wait between plays (lower = longer waits) |
| **Ebb & Flow** | How much time the track spends audible vs. silent |
| **In a group** | How fast the track's weight wears off (see [Groups](#groups)) |

---

## Playback Mode

**What it does:** Determines how a track loops and behaves over time. There are four modes:

- **Background:** plays all the time, looping smoothly. Rain, wind, a fire.
- **Intermittent:** plays once, then goes quiet before playing again. *Interval* sets the wait. In a group, the group decides when it plays. Bird calls, a thunder crack, a door.
- **Ebb & Flow:** fades in, plays a while, fades out, then stays quiet before coming back. *Interval* sets how much of the time it's heard. Distant traffic, a passing crowd.
- **Auto:** picks for you. Under 15 seconds plays Intermittent, longer plays Ebb & Flow. At 100% *interval*, either plays as Background.

Before 1.5.0, Background was called Continuous, Intermittent was Sparse, and Ebb & Flow was Presence. Your saved settings keep working.

### Auto (Recommended Default)

Auto works well for most tracks. Only change it if you want specific behavior. The 15-second cut-off is the theme's [Short File Threshold](#short-file-threshold).

---

### Background

**What it does:** The track loops forever with smooth crossfade transitions between the end and beginning.

**Best for:**
- Background ambience that should always be present (rain, wind, flowing water, HVAC hum)
- Music or drones
- Long atmospheric recordings

**How it sounds:** A steady, constant layer of sound. The crossfade ensures you don't hear a jarring "restart" when the audio loops.

**Example uses:**
- `steady_rain.mp3` - Constant rain backdrop
- `ocean_waves.mp3` - Steady wave sounds
- `forest_ambience.mp3` - Background forest atmosphere
- `cafe_chatter.mp3` - Constant crowd murmur

---

### Intermittent

**What it does:** The track plays once at full volume, then waits before playing again. The wait time depends on the Interval setting. In a group, the group decides when it plays.

**Best for:**
- Short sound effects that would be annoying if they looped constantly
- Occasional accents and punctuation sounds
- Any sound that happens intermittently in real life

**How the timing works:**

| Interval | Approximate Wait Between Plays |
|----------|-------------------------------|
| 100% | ~3 minutes |
| 50% | ~15 minutes |
| 10% | ~27 minutes |

*Note: Actual timing varies by ±30% to feel more natural*

**Example uses:**
- `thunder_crack.mp3` at 20% Interval - Occasional thunder, not constant
- `bird_call.mp3` at 40% Interval - Birds chirp now and then
- `door_creak.mp3` at 15% Interval - Rare creaky door in a haunted house theme
- `horse_whinny.mp3` at 25% Interval - Occasional horse sounds in a stable theme

**Why Intermittent exists:** A 3-second bird call looping every 3 seconds sounds ridiculous. Intermittent lets short sounds appear naturally without overwhelming the mix.

---

### Ebb & Flow

**What it does:** The track smoothly fades in and out over time, creating a dynamic, breathing atmosphere. Unlike Intermittent (which plays once and stops), Ebb & Flow keeps the audio playing while audible and fades it up and down.

**Best for:**
- Sounds that should come and go gradually
- Creating the feeling of changing conditions (weather, time of day)
- Adding movement and life to static soundscapes

**How it creates realism:**

Think about how rain sounds in real life. It doesn't instantly start and stop: intensity builds and fades. Wind gusts, grows stronger, then calms. Ebb & Flow recreates this.

**The fade cycle:**
1. Track fades in smoothly over several seconds
2. Plays at full volume for a while
3. Fades out smoothly
4. Stays silent for a period
5. Fades back in again
6. Cycle repeats with randomized timing

**Interval controls the balance:**
- **High (80-100%):** Mostly audible, brief quiet periods
- **Medium (40-60%):** Equal time audible and silent
- **Low (10-30%):** Mostly silent, occasional appearances

### Real-World Examples

**Example 1: Dynamic Rainstorm**

Instead of constant rain:
- `rain_light.mp3` - Background (always present as base layer)
- `rain_heavy.mp3` - **Ebb & Flow at 40% Interval** (heavy rain fades in and out)
- `rain_on_window.mp3` - **Ebb & Flow at 60% Interval** (close rain sounds come and go)

Result: The rain intensity naturally varies. Sometimes it's light, sometimes heavy downpours fade in, then ease off. Feels like real weather.

**Example 2: Forest at Dawn**

- `forest_base.mp3` - Background (constant ambient)
- `morning_birds.mp3` - **Ebb & Flow at 70% Interval** (bird chorus ebbs and flows)
- `wind_through_leaves.mp3` - **Ebb & Flow at 50% Interval** (wind gusts come and go)
- `distant_owl.mp3` - Intermittent at 15% Interval (occasional owl call)

Result: The forest feels alive. Birds don't sing constantly—their chorus swells and fades naturally. Wind moves through in gusts rather than blowing steadily.

**Example 3: Coffee Shop**

- `cafe_ambience.mp3` - Background (constant crowd murmur)
- `espresso_machine.mp3` - Intermittent at 30% Interval (occasional coffee being made)
- `nearby_conversation.mp3` - **Ebb & Flow at 40% Interval** (conversation drifts in and out of earshot)
- `cup_clinking.mp3` - Intermittent at 25% Interval (occasional dish sounds)

Result: The coffee shop feels dynamic. Conversations naturally fade in as people sit nearby, then fade as they leave or you tune them out.

---

## Gapless Loop

**Where:** offered for Background tracks (and long Auto tracks) outside groups.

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

## Groups

A group is a folder inside the theme. Groups replace the old per-track **Exclusive** switch: instead of checking Exclusive on each track, put the tracks that should take turns in one group.

Each group has a **Mode**, picked in the group's row in the Theme Editor:

- **Intermittent** (the default): one track at a time, with a gap between them.
- **Merry-go-round:** a continuous bed. Each file crossfades into the next.
- **Intrusion:** a layer a preset turns on, like rain over a campsite. It can hold files linked from other themes.

- **Take turns:** a group is a folder of tracks. In an Intermittent group only one plays at a time, never overlapping. Use it for sounds that shouldn't pile up, like thunder cracks or songs from one musician.
- **Group mode:** Intermittent plays one track at a time with a gap; Merry-go-round makes a continuous bed.
- **Gap:** after a track finishes, the group waits a random time in this range (minutes) before the next one starts. Different groups don't wait for each other.
- **Intermittent group:** on its turn, a track plays its whole file once, start to finish, then hands over. Background and Ebb & Flow are for the ambience outside groups.
- **Merry-go-round:** one file plays, then crossfades into another picked at random, never the same one twice in a row. Crossfade sets the overlap. One file crossfades into itself. Use 3 or more files of the same scene for a bed that never repeats the same way.
- **Weight:** each time a track plays, it gets heavier and is less likely to be picked next. The weight wears off as other tracks play. The same track never plays twice in a row.
- **Interval:** how fast a track's weight wears off. Higher comes back sooner; lower plays less often.
- **Group volume, interval, mute:** scale every track in the group.
- **Moving tracks:** drag a track onto a group, or use its ⋯ menu.
- **Deleting a group:** keeps its files; they move back into the theme.

Add a group with **New group** in the Theme Editor. Groups show as sections in the track table that you can collapse; the Mode, and the Gap or Crossfade, are in the group's row. On disk, a group is a subfolder of the theme folder.

### Merry-go-round

A Merry-go-round group turns a few recordings of the same scene into one continuous bed. One file plays, then crossfades into another picked at random, never the same one twice in a row. **Crossfade** (seconds, under the group's name) sets the overlap. A single file crossfades into itself.

**Tip:** use 3 or more recordings of the same scene for a bed that never repeats the same way.

**Recordings that fade in and out on their own:** set the Crossfade at least as long as the file's fade, so the next file is already playing while this one fades.

### Intrusion

- **Intrusion group:** a group in Intrusion mode, marked 🔗. Its tracks keep their own mode and settings, and it can hold files linked from other themes.
- **Linked file:** plays here but stays in its own theme. Add one with the group's ⋯ › Add from another theme. New links start muted. If the file is gone, it shows Missing.
- **Presets:** turn intrusion tracks on and other tracks off, like rain that mutes the crickets. A preset that turns intrusion tracks on shows ⚭.

See [Themes](Themes#intrusions) for how to add files from another theme, with an example.

### Example: Medieval Tavern

Your tavern theme has three different lute melodies in a group called "Lute":
- `Lute/lute_greensleeves.mp3`
- `Lute/lute_folk_song.mp3`
- `Lute/lute_ballad.mp3`

And sounds outside the group:
- `pub_chatter.mp3` - Background
- `fireplace.mp3` - Background
- `door_opening.mp3` - Intermittent

**What happens:** The pub chatter and fireplace play all the time. Now and then one lute song plays, whole, start to finish. When it ends, the group waits its gap, then picks another song. You never hear two lute songs at once, and the same song never plays twice in a row.

---

## Mute Toggle

**What it does:** Completely silences a track without removing it from the theme.

**When to use it:**
- Quickly disable a track you don't want right now
- A/B test your mix with and without certain sounds
- Temporarily silence a sound without losing its settings

**Tip:** Muted tracks stay in the theme with all their settings preserved. Use mute instead of deleting if you might want the sound later.

When the mute button or a preset turns a track on or off, it fades in or out over 3 seconds instead of cutting.

---

## Short File Threshold

**What it does:** In Auto mode, files shorter than this play Intermittent and longer ones play Ebb & Flow.

**Default:** 15 seconds

**Where to find it:** In the Theme Editor's **⋯** menu (one value per theme, not per track)

**How to adjust:**
1. Edit the theme
2. Open the editor's **⋯** menu and find **Short file threshold**
3. Increase it if longer sounds are repeating too often
4. Decrease it if short sounds aren't playing enough

**Example:** If you have a 20-second bird song that's looping annoyingly, increase the threshold to 25 seconds so Auto treats it as a short file and plays it Intermittent instead.

---

## Saving Your Settings

- **Live:** changes are heard on speakers playing this theme, and on this device with Preview mix.
- **Cancel:** Reverts unsaved changes.
- **Save Theme:** Saves theme with all changes (presets, name, etc) Required after saving a preset.

### Creating Presets

If you've customized a theme and want to save your settings for later:
1. Use **New** in the presets area at the bottom of the Theme Editor to make a preset from the current mix
2. Give it a descriptive name (for example "Calm Morning", "Intense Storm", "Sleep Mode")
3. Click **Save Theme**
4. Pick the preset on a channel card or in the Theme Editor

See the [Presets](Presets) page for more details.

---

## Recipe: Building a Realistic Soundscape

Here's a step-by-step approach to creating natural-sounding ambience:

### 1. Start with a base layer
Choose 1-2 steady sounds that establish the environment:
- Forest: constant forest ambience, flowing stream
- Beach: ocean waves, distant seagulls
- City: traffic hum, distant sirens

Set these to **Background**.

### 2. Add dynamic layers
Choose 2-3 sounds that should come and go:
- Forest: wind through leaves, bird chorus
- Beach: wind gusts, closer wave crashes
- City: car horns, people walking by

Set these to **Ebb & Flow at 40-70% Interval**.

### 3. Add occasional accents
Choose 1-3 short sounds that punctuate the atmosphere:
- Forest: specific bird calls, branch crack
- Beach: seagull cry, distant boat horn
- City: dog bark, bicycle bell

Set these to **Intermittent at 15-40% Interval**.

### 4. Consider groups
If you have multiple similar accents (different bird calls, various car horns), put them in a group so they take turns and don't pile up. If you have a few recordings of the same scene, put them in a Merry-go-round group for one continuous bed.

### 5. Balance volumes
Play the mix and adjust volumes so no single sound dominates unless intentional. Background layers should support, not compete with, accent sounds.

### 6. Save as preset
Once you're happy, save as a preset. Then try creating variations:
- "Daytime" vs "Nighttime" (different bird sounds enabled)
- "Calm" vs "Stormy" (different Interval values)
- "Focused" vs "Immersive" (fewer vs more accent sounds)
