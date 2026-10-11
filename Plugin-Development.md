# Plugin Development

> **Coming in the next release.** The plugin framework described here (events, actions, scheduler, triggers, notifications, pages and Connections sections) is not in the current release yet.

This page is for people who write plugins. To install, update, switch off or remove plugins, see [Plugins](Plugins).

The complete developer guide is **[docs/PLUGIN_DEVELOPMENT.md](https://github.com/synssins/sonorium/blob/main/docs/PLUGIN_DEVELOPMENT.md)** in the repository. This page is a short overview of what it covers.

---

## What a plugin is

A plugin is a folder with a Python file (`plugin.py`) and, optionally, a `manifest.json` that describes it. The class in `plugin.py` extends `BasePlugin`. Sonorium loads the folder from the `plugins` folder in its config folder.

A plugin doesn't change Sonorium's code. It works through a set of services that Sonorium offers, the way an app on a phone uses the phone's camera or notifications instead of rewiring the phone. These services are documented, and their names and fields are only ever added to, never renamed or removed, so a plugin keeps working across Sonorium versions.

A working example is in [docs/examples/trigger_play_channel](https://github.com/synssins/sonorium/tree/main/docs/examples/trigger_play_channel): a webhook trigger that plays a channel.

---

## What a plugin can use

| Service | What it does | Example |
|---|---|---|
| **Settings** | Values the user sets once, shown under the plugin on **Settings → Plugins** and saved as they change | A default volume |
| **Events** | Sonorium announces what happens (a channel started, a speaker went offline, a sequence moved to its next step); a plugin follows the events it needs | Log every time the bedroom channel starts |
| **Actions** | Everything the web UI can do with channels: create, play, stop, change the theme, preset, volume or speakers, run a sequence or playlist | Start a channel at 20% volume |
| **Scheduler** | Jobs that run at set times and are kept across restarts: once, daily, weekly, a cron line or an interval | Weekday wake-up at 07:00 |
| **Webhook triggers** | Addresses that another device calls to make the plugin act | A button on an ESP32 that plays the kitchen channel |
| **Notifications** | A plugin sends messages; notifier plugins deliver them (for example to a chat app), and rules decide which events go where | A message when a speaker goes offline |
| **Pages** | Pages described as data (text, fields, tables and buttons) for Sonorium to draw in its style; a plugin can't send HTML or scripts | An alarms page |
| **Connections** | Another system's address and credentials, kept by Sonorium, with secrets never sent back to the browser, and a connection test | A hub's address and access token |

The web UI doesn't show plugin pages and Connections sections yet; they are available through the API (`GET /api/extensions`).

Programs outside Sonorium can follow the same events as a live stream (Server-Sent Events), with a token or a key from **Settings → Keys** (see [Sign-in and Users](Sign-in-and-Users#keys)).

---

## Packaging

- **One plugin, one `.zip`:** the plugin folder zipped, uploaded on **Settings → Plugins** with **Upload plugin**. A plugin with the same id is replaced, and its settings, jobs and connection values are kept.
- **The Catalog** lists plugins in [`plugins/catalog.json`](https://github.com/synssins/sonorium/blob/main/plugins/catalog.json), with their `.zip` files next to it. Raise the version for every release: Sonorium offers an update when the Catalog's version differs from the installed one.

---

## Security

A plugin runs inside Sonorium, with Sonorium's access. Tokens for triggers and the event stream are stored as hashes; secret connection values are kept in a file only Sonorium's user can read, and are never sent back to the browser. The details are in section 11 of the developer guide.

---

## Testing

The repository's tests load plugins without Home Assistant. Section 12 of the developer guide shows how to test a plugin the same way, with fake speakers and channels.
