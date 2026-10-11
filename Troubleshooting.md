# Troubleshooting

Solutions to common Sonorium issues.

## No Sound

### Speakers Not Playing

**Symptom:** You press play, speakers show as "playing" in Sonorium, but no audio comes out.

**Most likely cause:** Stream URL uses hostname instead of IP address.

**Fix:**
1. Go to Home Assistant **Settings** → **Add-ons** → **Sonorium** → **Configuration**
2. Change `sonorium__stream_url` from `http://homeassistant.local:8008` to `http://YOUR_HA_IP:8008`
   - Example: `http://192.168.1.100:8008`
3. Save and restart Sonorium
4. Try playing again

**Why this happens:** Google Cast, Sonos, Echo, and many other speakers can't resolve `homeassistant.local`—they need an actual IP address.

### Speakers Muted

The speaker button left of a channel's Volume slider mutes the speakers: the sound sent to them goes silent. It is red while muted; press it again to unmute. Speakers may take a few seconds to go quiet or come back.

### Volume is Zero

**Check these in order:**
1. **Channel volume slider** - On the channel card in the Channels view (and the speaker button isn't red)
2. **Track volumes** - In the Theme Editor, are individual tracks or their group set to 0% or muted? Tracks in **Unassigned** don't play at all
3. **Master volume** - In Settings → Audio
4. **Speaker volume** - In your speaker's app or Home Assistant

### Wrong Speaker Selected

**Check:**
- The channel shows the correct speakers selected
- Speakers aren't disabled in Sonorium settings (Settings → Speakers)
- Home Assistant shows the speakers as available (not "unavailable")

---

## Speakers Not Appearing

### New Speaker Not Showing

**Fix:**
1. In the Home Assistant app: check the speaker is a `media_player` in Home Assistant (**Developer Tools** → **States**, filter by `media_player`). Sonorium lists Home Assistant's speakers by itself.
2. In the Docker version: go to **Settings** → **Speakers** and click **Rescan network**, or add the speaker by its address with **Add speaker** (see [Speakers](Speakers#how-to-add-a-speaker-by-its-address)).

### Speaker Was Working Before

**Check:**
- Speaker is powered on and connected to network
- Speaker shows as available in Home Assistant (not "unavailable")
- Sonorium hasn't disabled the speaker (Settings → Speakers)
- Home Assistant integration for that speaker is working

### Google Cast Device Not Playing

**Symptom:** the Cast device is listed and its volume changes, but no sound plays.

- The Cast device must be able to reach Sonorium's stream address (for example `http://192.168.1.100:8008/stream/channel1`). A Cast device on a separate network (a guest Wi-Fi or another VLAN) often can't: allow it to reach the computer running Sonorium on port 8008.
- When Sonorium can't find the Cast device's address itself, it asks Home Assistant to play the stream instead. The log then says "Using HA API fallback".
- Test from a phone or laptop on the same network as the Cast device: open the stream address in a browser. If it doesn't play there, the speaker can't reach it either.

---

## Themes Not Loading

### Theme Not Appearing

**If you created the theme in the UI:**
1. Refresh the Themes page
2. Check the addon logs for errors during theme creation

**If you added a folder via file system:**
1. Verify the folder is directly in `/media/sonorium/` (not nested inside another theme)
2. Ensure the folder contains at least one audio file
3. Verify files are supported formats: `.mp3`, `.wav`, `.flac`, `.ogg`
4. Click **Refresh** on the Themes page

### Theme Shows "0 tracks"

**Cause:** Theme folder exists but contains no playable audio files.

**Fix:**
- Use the upload button above the track list in the Theme Editor to add audio files
- If using file system, verify file extensions are correct (case-sensitive on some systems: `.MP3` vs `.mp3`)
- Check files aren't corrupted by playing them in another app
- Look at addon logs for decoding errors

### Settings Not Saving

**Check:**
- In the Theme Editor, click **Save Theme**; **Cancel** reverts unsaved changes
- Ensure the addon has write permissions to the media folder
- Disk isn't full
- Check addon logs for permission errors

---

## Audio Quality Issues

### Audio Cuts Out or Stutters

**Common causes and fixes:**
- **Network congestion** - Use wired Ethernet for Home Assistant if possible
- **Too many channels** - Reduce number of simultaneous channels
- **WiFi interference** - Move speakers closer to access point or add coverage
- **Server resources** - Check HA CPU/memory usage

### Pops or Clicks at Loop Points

**Cause:** Audio file doesn't loop cleanly, and Gapless mode is enabled.

**Fixes:**
- Turn off **Gapless** for that track, so Sonorium blends the end into the start
- Or set **Fade in** and **Fade out** on the file (the track's ⋯ menu)
- Or edit the audio file so it loops cleanly

### Tracks Sound Repetitive

**Symptoms:** Same sounds playing over and over, mix feels artificial

**Fixes:**
- Set tracks to **Ebb & Flow** so their volume changes instead of staying at one level
- Lower an Intermittent track's **Interval** so it isn't heard as often
- Set short files to **Intermittent** (play once, wait, repeat)
- Add more variation (multiple thunder sounds, different bird calls)
- Use longer audio files (feel less repetitive)
- Put similar accent sounds in a **group** so they take turns and don't pile up

---

## Playback Mode Issues

Mode names changed in 1.5.0: Continuous is now **Background**, Sparse is **Intermittent**, Presence is **Ebb & Flow**, and the "How often" slider is **Interval**. In 1.6.1 **Auto** and **Intrusion groups** are retired, and Ebb & Flow's slider is **Duration**.

### A Track Doesn't Play

- Tracks in **Unassigned** don't play. New uploads and files added from another theme start there. Pick each file's Mode, or drag it into a section or a group.
- A linked file whose source is gone shows **Missing** and doesn't play.

### Intermittent Track Playing Too Often

**Symptom:** An Intermittent sound keeps playing back-to-back

**Understand the timing:**
- 100% Interval = ~3 minute gap between plays
- 50% Interval = ~16 minute gap
- 10% Interval = ~27 minute gap
- Each wait varies by up to 30% either way

**For tracks in a group:**
- The group's **Gap** sets the wait after any of its tracks finishes. Raise it to space them out.
- A track's Interval sets how fast its weight wears off. Lower it to play that track less often.

**If still too frequent:**
- Lower the Interval
- Check if multiple similar tracks are competing
- Put tracks that shouldn't overlap in an Intermittent group

### Grouped Tracks Overlapping

Tracks in one group never overlap. Tracks in different groups don't wait for each other, so move tracks that should take turns into the same group.

### Ebb & Flow Hardly Changes

An Ebb & Flow track is always heard; its volume moves at random between the minimum and maximum set on its Volume slider.

**Check:**
- The minimum and maximum are far enough apart. Close together, the volume hardly changes
- **Duration**: shorter means the volume changes more often
- The track is in the **Ebb & Flow** section, not **Background**. A track in a group plays its group's way
- For a sound that comes and goes, turn on **Pause between plays** in the track's ⋯ menu
- Track isn't muted

### A File Starts or Ends Abruptly

Set **Fade in** and **Fade out** (seconds) in the track's ⋯ menu. They apply every time the file starts or ends, including each loop. Empty is off.

### Short Sound Looping Constantly

**Cause:** The track is in **Background**.

**Fix:**
- Move the track to **Intermittent**

---

## Playback Issues

### "Failed to load theme stream" or "Failed to play theme"

These show when the browser can't play a theme's preview.
1. Click **⋯** in the top right of the Themes page, then **Refresh**, and try again.
2. Check the log (**Settings → Logs**) for the error.
3. If it keeps happening, restart Sonorium.

### Sequence or Playlist Doesn't Move On

- A sequence or playlist set on a stopped channel starts when the channel plays, or when you listen to it in the browser.
- The line under the channel's boxes shows the step or entry playing and, while it plays, when the next one starts. **Next** skips ahead.
- Picking a preset by hand stops a running sequence. Picking a theme by hand stops a playlist.
- A sequence with **Stop** at the end stays on its last preset.
- A playlist without **Repeat** stops the channel after the last entry.

### Channel Stuck "Playing" But Silent

**Fix:**
1. Check the speaker button left of the Volume slider isn't red (muted)
2. Stop the channel
3. Wait a few seconds
4. Start again
5. If persists, restart the addon

---

## Web Interface Issues

### UI Not Loading

**Check:**
- Addon is running (check Add-ons page in HA)
- Try accessing directly: `http://YOUR_HA_IP:8008`
- Clear browser cache (Ctrl+Shift+R or Cmd+Shift+R)
- Try a different browser

### Forgotten Password (next release)

Sign-in is coming in the next release. If you can't sign in:
- With a phone linked to your account, click **Forgot password?** on the sign-in screen and sign in with a code from the phone.
- Without one, set `BYPASS_LOGIN=true` (Docker) or `bypass_login: true` (Home Assistant app), restart Sonorium, reset your password under **Settings → Users & devices**, then set it back to false and restart.

See [Sign-in and Users](Sign-in-and-Users#forgotten-password).

### Browser Warns About the Certificate on Port 8808 (next release)

Port 8808 uses a certificate Sonorium makes itself, which browsers don't know. The warning is expected; use port 8008 in a browser. See [Addresses and ports](Sign-in-and-Users#addresses-and-ports).

### UI Loads But Buttons Don't Work

**Check:**
- JavaScript errors in browser console (press F12)
- Try refreshing the page
- Clear browser cache
- Try private/incognito mode

### Mobile Layout Issues

On a phone:
- A top bar with the menu button is always there
- The menu opens downward and closes when you pick a page or tap the button again
- Settings expands in place inside the menu

**If still having issues:**
- Try landscape orientation for complex editing
- Clear browser cache to get latest CSS
- Report specific problems on GitHub

---

## Home Assistant Integration

### Sonorium Not in Sidebar

**Fix:**
1. Ensure addon is running
2. Go to **Settings** → **Add-ons** → **Sonorium**
3. Enable "Show in sidebar"
4. Refresh Home Assistant (or wait a moment)

### API Errors

**Check:**
- Addon logs for specific error messages
- Home Assistant core logs
- Network connectivity between HA and addon

---

## Understanding Logs

### Finding Addon Logs

1. Go to **Settings** → **Add-ons** → **Sonorium**
2. Click the **Logs** tab
3. Look for error messages (usually highlighted)

In the Docker version, and in the app itself, **Settings → Logs** shows the same messages, with search, filters, copy and download.

### Messages worth knowing

- `Sonorium 1.6.1 (Docker) ready: 6 themes, 50 speakers detected, 1 channels, MQTT connected`: Sonorium started; the numbers show what it found.
- `Theme refresh complete: N themes loaded`: the themes were read again (after an upload, an import or **Refresh**).
- `Channel N: Client connected` / `Client disconnected`: a speaker or a browser started or stopped listening to channel N.
- `Using HA API fallback`: Sonorium couldn't reach a Cast device directly and asked Home Assistant to play to it.
- Lines starting `Playback:` describe what a channel is doing: sequence steps, tracks fading in or out, mix level changes.

---

## Getting More Help

If you can't solve an issue:

1. **Check the logs** - Copy any error messages (**Settings → Logs** has copy and download)
2. **Note your setup:**
   - Home Assistant version
   - Sonorium version and install type (Home Assistant app or Docker), shown at the bottom left of the menu. On a phone, open the menu with the button in the top bar.
   - Speaker types (Google, Sonos, Echo, etc.)
3. **Describe what you tried** - What worked, what didn't
4. **Open an issue** - [GitHub Issues](https://github.com/synssins/sonorium/issues)

**Include in your issue:**
- Sonorium version
- Home Assistant version
- Speaker types
- Relevant log excerpts
- Steps to reproduce the issue
- What you expected vs. what happened
