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
1. Verify the speaker appears in Home Assistant as a `media_player` entity
   - Check **Developer Tools** → **States** → filter by `media_player`
2. Go to Sonorium **Settings** → **Speakers**
3. Click **Refresh Speakers**

### Speaker Was Working Before

**Check:**
- Speaker is powered on and connected to network
- Speaker shows as available in Home Assistant (not "unavailable")
- Sonorium hasn't disabled the speaker (Settings → Speakers)
- Home Assistant integration for that speaker is working

### Google Cast Device Not Playing (v1.2.66+)

**Symptom:** Cast device shows in Sonorium, volume control works, but no audio plays.

**Causes and fixes:**

1. **Cross-VLAN setup:**
   - v1.2.66+ automatically falls back to HA's `media_player.play_media` when IP can't be discovered
   - Check addon logs for "Using HA API fallback" message
   - If you see this message and still no audio, the stream URL may not be reachable from the Cast device's network

2. **Stream URL not reachable:**
   - The Cast device needs to access the stream URL (e.g., `http://192.168.1.100:8008/stream/channel1`)
   - If Cast is on a different VLAN, ensure routing allows Cast to reach the HA server on port 8008
   - Test by trying to access the stream URL from a device on the same network as the Cast

3. **mDNS not working:**
   - Sonorium tries mDNS discovery, but this won't work across VLANs
   - The HA API fallback (v1.2.66+) solves this—no mDNS needed

**Troubleshooting steps:**
1. Check addon logs for Cast-related messages
2. Verify HA can control the Cast device (change volume in HA)
3. If volume works but audio doesn't, the issue is stream accessibility
4. Ensure firewall/router allows Cast device to reach HA port 8008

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
- On Settings pages, click **Save** in the top bar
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
- Disable **Gapless** for that track (allows crossfade blending)
- Edit the audio file to create a clean loop point
- Increase crossfade duration (Settings → Audio)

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
- 50% Interval = ~15 minute gap
- 10% Interval = ~27 minute gap
- Actual timing varies by ±30% for natural feel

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

### "Failed to Load Theme Stream"

**Cause:** Theme lookup failed, often due to ID mismatch after renaming.

**Fix:**
1. Refresh themes (click Refresh on Themes page)
2. Try selecting the theme again
3. If persists, check addon logs for details

### "Failed to Play Theme"

**Cause:** Streaming endpoint error.

**Fixes:**
- Verify stream URL is correct (uses IP address)
- Check addon logs for specific error
- Restart the addon

### Sequence or Playlist Doesn't Move On

- A sequence or playlist set on a stopped channel starts when the channel plays.
- The **Now** line under the channel's fields shows the step or entry playing and when the next one starts. **Next** skips ahead.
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

### Common Log Messages

**Normal (no action needed):**
- `Loaded theme "X" with Y audio files`
- `Channel N: Started generator thread`
- `Client connected`
- `Speaker added to channel`

**Warnings (may need attention):**
- `Audio path does not exist` - Check your path configuration
- `No theme folders found` - Add themes to `/media/sonorium/`
- `Speaker unavailable` - Speaker is offline or disconnected

**Errors (action needed):**
- `KeyError: 'theme_id'` - Theme lookup failed, try refreshing themes
- `Permission denied` - File permission issues with media folder
- `Stream URL resolution failed` - Change to IP address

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
