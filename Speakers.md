# Speakers

Sonorium streams audio to any media player in your Home Assistant setup. This guide covers speaker selection, groups, and troubleshooting.

## Speaker Discovery

Sonorium automatically discovers all `media_player` entities in Home Assistant, organized by:
- **Floor** (if configured in HA)
- **Area** (room assignment)
- **Individual speakers**

### Refreshing Speakers
If you've added new speakers to Home Assistant:
1. Go to **Settings** → **Speakers**
2. Click **Refresh Speakers**

---

## Selecting Speakers

When creating or editing a channel, you can select speakers by:

### Individual Selection
Click specific speakers to include them.

### Area Selection
Click an area name to select all speakers in that room.

### Floor Selection
Click a floor name to select all speakers on that floor.

### Mixed Selection
Combine all methods—select a floor, then deselect specific speakers you don't want.

---

## Speaker Groups

Create reusable speaker combinations:

1. Go to **Settings** → **Speaker Groups**
2. Click **New Group**
3. Name your group (e.g., "Downstairs", "Party Mode")
4. Select the speakers to include
5. Save

### Using Groups
When selecting speakers for a channel:
1. Click **Groups** tab
2. Select a saved group
3. All speakers in that group are selected

### Editing Groups
1. Go to **Settings** → **Speaker Groups**
2. Click Edit on a group
3. Modify speakers or name
4. Save changes

---

## Live Speaker Management

Add or remove speakers from a playing channel without stopping playback:

### Adding Speakers
1. Edit the channel
2. Select additional speakers
3. Save—new speakers start playing immediately

### Removing Speakers
1. Edit the channel
2. Deselect speakers
3. Save—removed speakers stop, others continue

All speakers on the same channel hear identical audio (broadcast model).

---

## Disabling Speakers

Hide speakers you don't want Sonorium to use:

1. Go to **Settings** → **Speakers**
2. Find the speaker
3. Toggle it off

Disabled speakers:
- Don't appear in speaker selection
- Won't be included in area/floor selections
- Can be re-enabled anytime

Use this to hide:
- TV media players
- Devices that don't support HTTP streams
- Speakers reserved for other purposes

---

## Stream URL Configuration

Speakers receive audio via HTTP stream. The URL format is:
```
http://YOUR_HA_IP:8008/stream/channel1
```

### Common Issue: Speakers Can't Connect

Many speakers (Google Cast, Sonos) cannot resolve `homeassistant.local`.

**Fix:**
1. Go to **Settings** → **Add-ons** → **Sonorium** → **Configuration**
2. Change `sonorium__stream_url` to use your HA's IP address
3. Example: `http://192.168.1.100:8008`
4. Restart Sonorium

### Finding Your HA IP
- Check your router's device list
- In Home Assistant: **Settings** → **System** → **Network**
- Use a static IP or DHCP reservation for reliability

---

## Supported Speakers

Sonorium works with any media player that supports HTTP audio streams:

### Known Working
- Google Cast devices (Chromecast, Google Home, Nest speakers)
- Sonos speakers
- Amazon Echo (via HA integration)
- VLC media player
- Most smart speakers with HA integration

### May Have Issues
- Some Bluetooth speakers (depends on HA integration)
- Speakers behind restrictive firewalls
- Devices that only support specific protocols

### Not Supported
- Speakers without Home Assistant integration
- Audio-only Bluetooth (no network streaming)

---

## Multi-Room Audio

### Same Channel, Multiple Speakers
All speakers on the same channel hear identical audio. New speakers join at the current playback position—no independent streams.

### Different Channels, Different Themes
Run multiple channels with different themes:
- Channel 1: Forest theme → Living room speakers
- Channel 2: Rain theme → Bedroom speakers
- Channel 3: Ocean theme → Office speakers

### Volume Control
- **Channel volume:** Affects the audio stream itself
- **Speaker volume:** Set individually in Home Assistant or speaker apps

For consistent multi-room volume, set channel volume and let each room's speakers handle their own level.

---

## Troubleshooting

### Speaker Shows "Unavailable"
- Check the speaker is powered on
- Verify Home Assistant can see it
- Refresh speakers in Sonorium settings

### Speaker Not Playing
- Confirm stream URL uses IP address (not hostname)
- Check speaker supports HTTP audio streams
- Verify network connectivity between HA and speaker
- Look at speaker's current state in HA Developer Tools

### Audio Cuts Out
- Network congestion or WiFi issues
- Try wired connection if available
- Reduce number of simultaneous channels
- Check HA logs for streaming errors

### Delay Between Speakers
- Some delay is normal (network latency varies)
- Speakers on the same channel should be close in sync
- Significant delay may indicate network issues

### Speaker Plays Different Audio
- Ensure speakers are on the same channel
- Old streams may be cached—stop and restart
- Verify no other HA automations are controlling the speaker
