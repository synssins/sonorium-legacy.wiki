# Dashboard Cards

> **Coming in the next release.** The Sonorium dashboard cards are not in the current release yet. Until then, see [Dashboard Examples](Dashboard-Examples) for cards built from Home Assistant's standard cards.

Sonorium comes with cards for Home Assistant dashboards. They show a channel the way Sonorium does: the theme, the preset or sequence step, the volume and Play or Stop, without building a card from separate entities.

The cards work through the entities Sonorium publishes over MQTT (see [MQTT Entities](MQTT-Entities)), so they need both Home Assistant and MQTT linked to Sonorium.

---

## Installing the cards

The cards install themselves. When Sonorium is linked to both Home Assistant and MQTT, it adds the card file to Home Assistant as a dashboard resource:

- **Home Assistant app:** the file is copied to Home Assistant's `www` folder and registered as `/local/sonorium/sonorium-cards.js`.
- **Docker:** Home Assistant loads the file from Sonorium (`http://<sonorium address>:8008/static/ha/sonorium-cards.js`).

Refresh the dashboard in your browser afterwards. After a Sonorium update, a card shows **Sonorium updated, refresh this page** until the browser loads the new version.

### When the cards can't be added automatically

In the Docker version, **Settings → Connection** shows the cards' status under **MQTT**:

| Status | Meaning |
|---|---|
| **Dashboard cards: installed** | The resource is registered. |
| **Dashboard cards: installing…** | Sonorium is adding it now. |
| **Dashboard cards need Home Assistant** | Link Home Assistant first. |
| **Dashboard cards need MQTT** | Link MQTT first. |
| **Dashboard cards: add by hand** | Home Assistant didn't accept the resource. Pointing at the line shows why, and **Download** saves the card file. |

Home Assistant refuses the resource when its dashboards are set up in YAML, when the access token isn't an administrator's, or when Home Assistant uses `https` and Sonorium `http`. To add it by hand, put the file in Home Assistant's `www` folder and add it as a resource of type **JavaScript module** (Settings → Dashboards → ⋮ → Resources), at `/local/sonorium-cards.js` or wherever you placed it.

---

## Adding a card

1. Open a dashboard in Home Assistant and click the pencil to edit it.
2. Click **Add card** and type **Sonorium** in the search box.
3. Pick one of the four Sonorium cards: **Sonorium Tile**, **Sonorium Channel**, **Sonorium Player** or **Sonorium All channels**.

All four are the same card with a different layout, so the layout can be changed later in the card's editor.

---

## The four layouts

The screenshots below show the cards with Home Assistant's default dark theme; they follow whatever theme your dashboard uses.

### Tile

![Tile](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/cards-tile.png)

A compact card for one channel: its name, its theme and preset, and Play or Stop.

### Channel

![Channel](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/cards-channel.png)

The full controls for one channel: the **Theme** and **Preset** pickers, the sequence or playlist step with **Next**, the volume and **Play** or **Stop**. The sequence mark next to a preset name means a sequence is picked rather than a single preset.

### Player

![Player](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/cards-player.png)

The channel as a media player: the theme with its icon, the preset and channel name, Play or Stop, **Next** and the volume.

### All channels

![All channels](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/cards-all.png)

Every channel in one list, with how many are playing, each channel's volume, and Play or Stop.

---

## The card editor

![The card editor](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/cards-editor.png)

- **Channel:** the channel the card shows, or **All channels**. With **All channels** and the Tile, Channel or Player layout, the card shows one card per channel.
- **Layout:** Tile, Channel, Player or All channels.
- **Show:** which parts the card shows. The switches depend on the layout:

| Switch | Tile | Channel | Player | All channels |
|---|---|---|---|---|
| **Theme and preset pickers** | | ✓ | | |
| **Sequence or playlist step, with Next** | | ✓ | ✓ | |
| **Volume** | | ✓ | ✓ | ✓ |
| **Card name** | ✓ | ✓ | ✓ | ✓ |

With **Card name** on, a **Name** box appears; left empty, the card uses the channel's name (or "Sonorium" for All channels).

In YAML, the same card is:

```yaml
type: custom:sonorium-card
layout: channel        # tile, channel, player or all
channel: <channel id>  # or all
show_pickers: true
show_step: true
show_volume: true
show_name: false
```

---

## The channel popup

Clicking a channel's name on a Tile, Channel or All channels card, or **⋯** on a Channel card, opens the channel popup.

![The channel popup](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/cards-popup.png)

The popup is the channel as it looks on Sonorium's **Channels** page: the theme or playlist, the preset, the step with **Next**, the speaker mute button and the volume, **Recent changes**, and **Play** or **Stop**. **⋯** at the top opens Home Assistant's details window for the channel's status sensor.
