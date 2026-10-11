# Advanced Settings

> **Coming in the next release.** The playback values on **Settings → Advanced** are not in the current release yet.

**Settings → Advanced** holds the values that every theme's playback is built on: how long Intermittent tracks wait, how long fades last, how often an Ebb & Flow track changes direction. Think of them as the factory settings of the mixer. Each one applies to every theme and channel, unless a track or group sets its own.

Most people never need to change them. They are there for when a whole collection of themes sounds too busy, too sparse or too abrupt, and changing every track would take too long.

In the Home Assistant app, the page also lists features that are off by default and can be switched on (for example **Network speakers**, which adds speakers by IP address outside Home Assistant). Changing a feature needs a restart; **Restart now** appears in the top bar after a change.

---

## How to open Advanced

![Steps 1 and 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/advanced-1.png)

**1:** On the **Channels** page, click **Settings** in the menu on the left. The menu opens to show the settings pages.

**2:** Click **Advanced**.

![The Advanced page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/advanced-page.png)

The values are grouped by the part of playback they belong to: **Intermittent**, **Background**, **Fades**, **Ebb & Flow** and **New themes**. The badge next to the page title shows the install type.

---

## One value's row

![One value's row](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/advanced-row.png)

- **A: Setting:** the value's name.
- **B: Description:** what the value changes.
- **C: Default:** the value Sonorium comes with.
- **D: Value:** the value in use. Type a new one; it is saved as soon as you leave the box, and playing channels follow it. A value changed from the default is marked, and a value far outside the usual range is marked as a warning: it is allowed, but it may not sound right.
- **E: Back to the default:** puts the default back. It can only be clicked when the value has been changed.

---

## The values

| Setting | Default | What it changes |
|---|---|---|
| **Wait between plays** (Intermittent) | 180–1800 s | The shortest and longest wait between plays of an Intermittent track. A track's **Interval** slider picks a point in this range: 100% waits close to the shortest, 0% close to the longest. |
| **Wait randomness** (Intermittent) | 30 % | How far each wait strays from the Interval's point, either way. At 30%, a 10-minute wait can be anything from 7 to 13 minutes. |
| **Gap after a group's track** (Intermittent) | 120 s | The quiet time after a track in an Intermittent group, for every group that doesn't set its own **Gap**. |
| **Loop crossfade** (Background) | 1.5 s | How long a looping file crossfades into itself when it starts over. |
| **Merry-go-round crossfade range** (Background) | 1–60 s | The shortest and longest crossfade a Merry-go-round group can be given. |
| **Track fade** (Fades) | 6 s | How long a track fades in and out when it joins or leaves the mix. |
| **Switch fade** (Fades) | 3 s | How long a track fades when it's switched on or off, or muted. |
| **Long pause chance** (Ebb & Flow) | 12 % | How often a pause lasts 2 to 4 times longer than usual, so the pauses don't sound regular. |
| **Turn chance** (Ebb & Flow) | 35 % | How often a rise or fall changes direction partway. |
| **Short file threshold** (New themes) | 15 s | Files shorter than this start as Intermittent in a new theme. |

The shortest value of a range can't be above the longest, and a chance can't be above 100%.

### Example

A collection of forest themes has birds calling too often in every theme. Instead of moving the **Interval** slider of every bird track, raise the longest **Wait between plays** from 1800 to 2700 seconds. Every Intermittent track now waits longer at the same slider position, in every theme. Channels that are playing follow the change from each track's next wait.
