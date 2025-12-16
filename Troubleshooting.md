# Troubleshooting

Solutions to common Sonorium issues.

## No Sound

### Speakers Not Playing

**Symptom:** You press play, speakers show as "playing" in Sonorium, but no audio comes out.

**Likely cause:** Stream URL uses hostname instead of IP.

**Fix:**
1. Go to **Settings** → **Add-ons** → **Sonorium** → **Configuration**
2. Change `sonorium__stream_url` from `http://homeassistant.local:8008` to `http://YOUR_HA_IP:8008`
3. Restart Sonorium
4. Try playing again

### Volume is Zero

**Check:**
- Channel volume slider (on the channel card)
- Master volume (in Settings)
- Individual track volumes (in Track Mixer—are they all muted?)
- Speaker volume in your speaker's app

### Wrong Speaker Selected

**Check:**
- The channel shows the correct speakers
- Speakers aren't disabled in Sonorium settings
- HA shows the speakers as available

---

## Speakers Not Appearing

### New Speaker Not Showing

**Fix:**
1. Verify the speaker appears in Home Assistant as a `media_player` entity
2. Go to **Settings** → **Speakers** in Sonorium
3. Click **Refresh Speakers**

### Speaker Was Working Before

**Check:**
- Speaker is powered on
- Speaker shows as available in Home Assistant
- Network connectivity is working
- Sonorium hasn't disabled the speaker (check Settings → Speakers)

---

## Themes Not Loading

### Theme Not Appearing

**If you created the theme in the UI:**
1. Refresh the Themes page
2. Check the addon logs for errors during theme creation

**If you added a folder via file system:**
1. Verify the folder is in `/media/sonorium/` (not a subfolder of another theme)
2. Ensure the folder contains at least one audio file
3. Verify files are supported formats: `.mp3`, `.wav`, `.flac`, `.ogg`
4. Click **Refresh** on the Themes page

### Theme Shows "0 tracks"

**Cause:** Theme exists but contains no playable audio files.

**Fix:**
- Use the **Upload Tracks** button in the theme editor to add audio files
- If using file system, verify file extensions are correct (case-sensitive on some systems)
- Check files aren't corrupted (try playing in another app)
- Look at addon logs for decoding errors

### Settings Not Saving

**Check:**
- Settings save automatically when changed in the UI
- Ensure the addon has write permissions to the media folder
- Disk isn't full
- Check addon logs for permission errors

---

## Audio Quality Issues

### Audio Cuts Out or Stutters

**Causes:**
- Network congestion
- WiFi interference
- Too many simultaneous channels

**Fixes:**
- Use wired Ethernet for Home Assistant if possible
- Reduce number of active channels
- Move speakers closer to WiFi access point
- Check for network bandwidth issues

### Pops or Clicks at Loop Points

**Cause:** Audio file doesn't loop cleanly.

**Fixes:**
- Disable **Seamless Loop** for that track (enables crossfade)
- Edit the audio file to create a clean loop
- Use a longer crossfade duration (Settings → Audio)

### Tracks Sound Repetitive

**Fixes:**
- Reduce **Presence** so tracks don't play constantly
- Set short files to **Sparse** playback mode
- Add more variation (multiple thunder sounds, etc.)
- Use longer audio files

---

## Playback Issues

### "Failed to Load Theme Stream"

**Cause:** Theme lookup failed, often due to ID mismatch.

**Fix:**
1. Refresh themes
2. Try selecting the theme again
3. If persists, check addon logs for details

### "Failed to Play Theme"

**Cause:** Streaming endpoint error.

**Fixes:**
- Verify stream URL is correct
- Check addon logs for specific error
- Restart the addon

### Channel Stuck "Playing" But Silent

**Fix:**
1. Stop the channel
2. Wait a few seconds
3. Start again
4. If persists, restart the addon

---

## Web Interface Issues

### UI Not Loading

**Check:**
- Addon is running (check Add-ons page)
- Try accessing directly: `http://YOUR_HA_IP:8008`
- Clear browser cache
- Try a different browser

### UI Loads But Buttons Don't Work

**Check:**
- JavaScript errors in browser console (F12)
- Try refreshing the page
- Clear browser cache

### Mobile Layout Issues

**Tip:** The interface is optimized for desktop but works on mobile. Try landscape orientation for better experience.

---

## Home Assistant Integration

### Sonorium Not in Sidebar

**Fix:**
1. Ensure addon is running
2. Go to **Settings** → **Add-ons** → **Sonorium**
3. Enable "Show in sidebar"
4. Refresh Home Assistant

### API Errors

**Check:**
- Addon logs for specific error messages
- Home Assistant core logs
- Network connectivity

---

## Logs

### Finding Addon Logs

1. Go to **Settings** → **Add-ons** → **Sonorium**
2. Click **Logs** tab
3. Look for error messages (usually in red)

### Common Log Messages

**Normal:**
- `Loaded theme "X" with Y audio files`
- `Channel N: Started generator thread`
- `Client connected`

**Warnings:**
- `Audio path does not exist` - Check your path configuration
- `No theme folders found` - Add themes to `/media/sonorium/`

**Errors:**
- `KeyError: 'theme_id'` - Theme lookup failed, try refreshing
- `Permission denied` - File permission issues

---

## Getting More Help

If you can't solve an issue:

1. **Check the logs** - Copy any error messages
2. **Note your setup** - HA version, Sonorium version, speaker types
3. **Describe what you tried** - What worked, what didn't
4. **Open an issue** - [GitHub Issues](https://github.com/synssins/sonorium/issues)

Include:
- Sonorium version (shown in UI footer)
- Home Assistant version
- Speaker types (Google, Sonos, etc.)
- Relevant log excerpts
- Steps to reproduce the issue
