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
2. Click **Refresh from HA** (or **Rescan network** when network speakers are on)

Settings → Speakers lists every speaker grouped by floor and area. For each one you can rename it, set its area, set a volume offset, play a test sound, and turn it on or off.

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
2. Click **Add group** in the top bar
3. Name your group (for example "Downstairs", "Party Mode", "Whole House")
4. Tick floors, areas or speakers. A ticked floor or area also includes speakers added there later.
5. Save

### Using Groups
When selecting speakers for a channel:
1. Click the **Groups** tab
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
3. Save—removed speakers stop, others continue uninterrupted

All speakers on the same channel hear identical audio. This is a broadcast model—speakers join the stream in progress rather than starting their own independent playback.

---

## Disabling Speakers

Hide speakers you don't want Sonorium to use:

1. Go to **Settings** → **Speakers**
2. Find the speaker
3. Turn off its **Use** switch

Disabled speakers:
- Don't appear in speaker selection
- Won't be included in area/floor selections
- Can be re-enabled anytime

**Common reasons to disable:**
- TV media players (you probably don't want ambient sound on your TV)
- Devices that don't support HTTP audio streams
- Speakers reserved for other purposes (doorbell announcements, etc.)

---

## Stream URL Configuration

Speakers receive audio via HTTP stream. The URL format is:
```
http://YOUR_HA_IP:8008/stream/channel1
```

### Common Issue: Speakers Can't Connect

Many speakers (Google Cast, Sonos, Echo) cannot resolve `homeassistant.local`.

**Fix:**
1. Go to Home Assistant **Settings** → **Add-ons** → **Sonorium** → **Configuration**
2. Change `sonorium__stream_url` to use your HA's IP address
3. Example: `http://192.168.1.100:8008`
4. Save and restart Sonorium

### Finding Your HA IP Address
- Check your router's device list
- In Home Assistant: **Settings** → **System** → **Network**
- Use a static IP or DHCP reservation for reliability

---

## Supported Speakers

Sonorium works with any media player that supports HTTP audio streams.

### Home Assistant Addon

Sonorium can stream to any `media_player` entity in your Home Assistant setup:

- **Google Cast devices** (Chromecast, Google Home, Nest Hub, Nest speakers)
  - v1.2.66+: Works across VLANs via automatic HA API fallback
  - Sonorium uses pychromecast for direct control when possible
  - Falls back to HA's `media_player.play_media` when IP discovery fails
- **Sonos speakers** (native support via SoCo library with `force_radio=True`)
  - v1.2.66+: Fixed WebSocket errors in large HA installations (9000+ devices)
- Amazon Echo (via HA integration)
- VLC media player
- Music Assistant players
- Most smart speakers with Home Assistant integration

### Standalone Windows App

The Windows app supports these speaker types directly (no Home Assistant required):

- **Local Audio** - Play through your computer's default audio device
- **DLNA/UPnP** - Network speakers via DLNA protocol (SSDP discovery)
- **Sonos** - Direct Sonos streaming via SoCo library with `force_radio=True` mode
- **Arylic/Linkplay** - Native HTTP API streaming (`setPlayerCmd:play:{url}`)

### May Have Issues
- Some Bluetooth speakers (depends on HA integration capabilities)
- Speakers behind restrictive firewalls
- Devices that only support specific protocols (not HTTP streams)

### Not Supported
- Speakers without Home Assistant integration (for HA addon)
- Direct Bluetooth connections (audio-only, no network streaming)
- AirPlay-only devices (AirPlay 2 support is in development)

---

## Multi-Room Audio

### Same Channel, Multiple Speakers
All speakers on the same channel hear identical audio. When a new speaker is added to a playing channel, it joins at the current playback position—everyone hears the same thing at the same time.

### Different Channels, Different Themes
Run multiple channels with different themes simultaneously:
- **Channel 1:** Forest theme → Living room speakers
- **Channel 2:** Rain theme → Bedroom speakers
- **Channel 3:** Ocean theme → Office speaker
- **Channel 4:** Tavern theme → Game room

### Volume Control
- **Channel volume:** Affects the audio stream level sent to all speakers on that channel
- **Speaker volume:** Set individually via Home Assistant or each speaker's app

**Tip:** For consistent multi-room volume, set channel volume to a moderate level and adjust individual room volumes at the speaker level.

---

## Troubleshooting

### Speaker Shows "Unavailable"
- Check the speaker is powered on
- Verify Home Assistant can see it (check media_player entity in Developer Tools → States)
- Refresh speakers in Sonorium settings
- Check HA logs for integration errors

### Speaker Not Playing
1. **Check stream URL** - Must use IP address, not `homeassistant.local`
2. **Test the speaker** - Can it play other HTTP audio from HA?
3. **Check network** - Is the speaker on the same network as HA?
4. **Look at entity state** - In HA Developer Tools → States, find the media_player and check its state

### Cast Device on Different VLAN
If your Cast device is on a different network segment (VLAN) from Home Assistant:
- v1.2.66+ automatically falls back to HA's `media_player.play_media` service
- Check addon logs for "Using HA API fallback" message
- Verify HA can control the Cast device (test volume control)
- If volume works but audio doesn't, check the stream URL is reachable from the Cast device's network

### Audio Cuts Out
- **Network issues** - WiFi congestion or interference
- **Too many channels** - Reduce simultaneous streams
- **Resource limits** - Check HA server CPU/memory usage
- **Distance from router** - Try moving speakers or adding WiFi coverage

### Delay Between Speakers
Some delay is normal due to network latency. Speakers on the same channel should be reasonably synchronized, but perfect sync across WiFi is difficult.

- Minor delay (under 1 second) is typical
- Significant delay suggests network congestion
- Wired connections (Ethernet) reduce latency

### Speaker Plays Wrong Audio
- Ensure all speakers are on the same channel
- Old streams may be cached—stop the channel completely, wait a moment, restart
- Check no other HA automations are controlling the speaker
- Verify the channel is actually playing (check the Channels page)

### Echo or Double Audio
- The same speaker may be selected twice (once directly, once via area/group)
- Check speaker isn't also controlled by another integration playing the same content
- Verify only one Sonorium channel is targeting that speaker
