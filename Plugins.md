# Plugins

> **Coming in the next release.** Uninstalling built-in plugins, plugin settings under each plugin, and the Users and Integration plugins are not in the current release yet.

A plugin adds a feature to Sonorium without changing Sonorium itself, in the way an app adds a feature to a phone. A plugin can import themes from another website, merge two themes, handle sign-in, or connect Sonorium to another system.

Plugins are managed on **Settings → Plugins**.

---

## The plugins that come with Sonorium

These four are installed with Sonorium and marked **Built-in**:

| Plugin | What it does | Starts |
|---|---|---|
| **Ambient Mixer Importer** | Imports a mix from Ambient-Mixer.com as a new theme, or as a preset of a theme you have | Off |
| **Theme Merge** | Merges two themes: into a new theme, or into either of the two. Tracks, groups, linked files and presets come along | Off |
| **Users** | Accounts, sign-in and roles (see [Sign-in and Users](Sign-in-and-Users)) | On |
| **Integration** | Keys for devices and programs (see [Keys](Sign-in-and-Users#keys)) | On |

A built-in plugin is updated with Sonorium: when an update brings a newer version of it, Sonorium replaces the installed copy the next time it starts.

---

## The Plugins page

![The Plugins page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/plugins-page.png)

- **A: Installed, Catalog:** **Installed** lists the plugins you have, with how many. **Catalog** lists the plugins you can download.
- **B: Arrow:** shows or hides the plugin's form: its fields, buttons and settings. A plugin that is off, or has nothing to show, can't be opened.
- **C: Version and Built-in:** the installed version. **Built-in** marks a plugin that comes with Sonorium.
- **D: On:** switches the plugin on or off.
- **E: ⋯:** more options for the plugin: **Uninstall…**.
- **F: Upload plugin:** installs a plugin from a `.zip` file.
- **G: ⋯:** **Plugin requirements…** shows what a plugin `.zip` has to contain.

---

## A plugin's form and settings

A plugin that is on, and has something to show, opens below its row. The form has up to three parts.

![A plugin's form](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/plugin-settings.png)

- **A: Arrow:** opens and closes the form.
- **B: Fields:** what the plugin needs for its next job. For Ambient Mixer Importer: the address of the mix, the theme to import into (or a new theme), and names for the theme and the preset.
- **C: Buttons:** start the job with the fields above. **Import Soundscape** imports the mix; **Refresh Theme List** reloads the list of themes in **Import To**.
- **D: Settings:** values the plugin keeps between jobs, such as how Ambient Mixer Importer spots files it already has. A setting is saved as soon as you change it.

---

## How to switch a plugin on or off

![Steps 1 and 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/plugins-1.png)

**1:** On the **Channels** page, click **Settings** in the menu on the left. The menu opens to show the settings pages.

**2:** Click **Plugins**.

![Steps 3 and 4](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/plugins-off.png)

**3:** Click the plugin's **On** switch.

A plugin that is off does nothing, and its pages and menu items are hidden. For example, with **Integration** off, **Keys** is no longer in the Settings menu. Switching it back on brings them back.

**4:** Switching off **Users** asks first, because Sonorium is then open to anyone on your network. Click **Switch off** to confirm, or **Cancel** to keep it on.

---

## How to install a plugin from the Catalog

The Catalog is a list of plugins published with Sonorium. Installing one downloads it from GitHub, so Sonorium needs internet access for this.

**1:** On the **Channels** page, click **Settings** in the menu on the left.

**2:** Click **Plugins** (see the screenshot above).

![Steps 3 and 4](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/plugins-catalog.png)

**3:** Click **Catalog**.

**4:** Click **Install** on the plugin's row. A plugin you already have shows **Installed** instead.

The plugin is added to the **Installed** list, switched off. Switch it on to use it.

### Updating a plugin

When the Catalog has a different version of a plugin you have, its row shows **Update** instead of **Installed**. Click **Update** to install that version. The plugin's settings are kept.

---

## How to install a plugin from a file

A plugin you got elsewhere comes as a `.zip` file.

**1:** On the **Channels** page, click **Settings** in the menu on the left.

**2:** Click **Plugins**.

**3:** Click **Upload plugin** in the top right (**F** on the Plugins page above).

**4:** Choose the `.zip` file and confirm.

A plugin with the same id as one you have replaces it; its settings are kept.

Install only plugins you trust. A plugin runs inside Sonorium, with the same access to your themes, settings and speakers as Sonorium itself, in the same way as a Home Assistant add-on.

---

## How to uninstall a plugin

**1:** On the **Channels** page, click **Settings** in the menu on the left.

**2:** Click **Plugins**.

![Steps 3 and 4](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/plugins-uninstall-1.png)

**3:** Click **⋯** on the plugin's row.

**4:** Click **Uninstall…**.

![Step 5](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/plugins-uninstall-2.png)

**5:** Click **Uninstall** to confirm.

The plugin's files are removed, with its scheduled jobs and saved connection details. Built-in plugins can be uninstalled too. An uninstalled built-in plugin stays uninstalled when Sonorium restarts or updates. **Ambient Mixer Importer** and **Theme Merge** can be installed again from the **Catalog**.

Uninstalling **Users** asks first, because Sonorium is then open to anyone on your network. The accounts stay in Sonorium's config folder.

---

## Writing a plugin

Plugins are written in Python. The full developer guide is [docs/PLUGIN_DEVELOPMENT.md](https://github.com/synssins/sonorium/blob/main/docs/PLUGIN_DEVELOPMENT.md) in the repository; [Plugin Development](Plugin-Development) gives an overview.
