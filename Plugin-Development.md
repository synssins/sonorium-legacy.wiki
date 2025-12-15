# Plugin Development

This guide covers how to create plugins for Sonorium. Plugins extend Sonorium's functionality—importing themes from external sources, adding new features, or integrating with other services.

> **Note:** This is advanced documentation for developers. If you're just using Sonorium, see the [Getting Started](Getting-Started) guide instead.

## Overview

Plugins are Python modules that live in `/config/sonorium/plugins/`. Each plugin is a directory containing:
- `plugin.py` - Main plugin code with a class extending `BasePlugin`
- `manifest.json` - Plugin metadata (auto-generated if missing)

## Plugin Structure

```
/config/sonorium/plugins/
└── my_plugin/
    ├── manifest.json
    └── plugin.py
```

### manifest.json

```json
{
  "id": "my_plugin",
  "name": "My Plugin",
  "version": "1.0.0",
  "description": "What this plugin does",
  "author": "Your Name",
  "entry_point": "plugin.py",
  "plugin_class": "MyPlugin",
  "settings_schema": {
    "api_key": {"type": "string", "default": ""},
    "auto_import": {"type": "boolean", "default": true}
  },
  "ui_type": "form",
  "requires": []
}
```

| Field | Description |
|-------|-------------|
| `id` | Unique identifier (lowercase, underscores) |
| `name` | Display name shown in UI |
| `version` | Semantic version (X.Y.Z) |
| `description` | Brief description of functionality |
| `author` | Plugin author |
| `entry_point` | Python file containing the plugin class |
| `plugin_class` | Name of the class extending BasePlugin |
| `settings_schema` | Configuration options (see Settings Schema below) |
| `ui_type` | UI rendering type: `form`, `custom`, or `none` |
| `requires` | Python package dependencies |

### Settings Schema

Define configuration options users can set:

```json
"settings_schema": {
  "api_key": {
    "type": "string",
    "default": "",
    "description": "API key for the service"
  },
  "max_downloads": {
    "type": "integer",
    "default": 10,
    "min": 1,
    "max": 100
  },
  "enabled_features": {
    "type": "boolean",
    "default": true
  }
}
```

Supported types: `string`, `integer`, `boolean`, `float`

---

## BasePlugin Class

All plugins extend `BasePlugin`:

```python
from sonorium.plugins.base import BasePlugin
from pathlib import Path

class MyPlugin(BasePlugin):
    # Plugin metadata (can also be in manifest.json)
    id = "my_plugin"
    name = "My Plugin"
    version = "1.0.0"
    description = "What this plugin does"

    def __init__(self, plugin_dir: Path, settings: dict):
        super().__init__(plugin_dir, settings)
        # Initialize your plugin

    async def on_load(self):
        """Called when plugin is loaded/enabled."""
        pass

    async def on_unload(self):
        """Called when plugin is unloaded/disabled."""
        pass

    def get_ui_schema(self) -> dict:
        """Define the plugin's UI form."""
        return {
            "type": "form",
            "fields": [...],
            "actions": [...]
        }

    async def handle_action(self, action: str, data: dict) -> dict:
        """Handle UI actions (button clicks, form submissions)."""
        if action == "import":
            return await self._do_import(data)
        return {"error": "Unknown action"}

    # Optional theme hooks
    async def on_theme_created(self, theme_id: str):
        """Called when a new theme is created."""
        pass

    async def on_theme_deleted(self, theme_id: str):
        """Called when a theme is deleted."""
        pass
```

### Lifecycle Methods

| Method | When Called |
|--------|-------------|
| `__init__` | Plugin instantiation |
| `on_load` | Plugin enabled or Sonorium starts |
| `on_unload` | Plugin disabled or Sonorium stops |
| `on_theme_created` | New theme added to library |
| `on_theme_deleted` | Theme removed from library |

### UI Schema

Define forms for user interaction:

```python
def get_ui_schema(self) -> dict:
    return {
        "type": "form",
        "fields": [
            {
                "name": "url",
                "type": "url",
                "label": "Import URL",
                "required": True,
                "placeholder": "https://example.com/soundscape"
            },
            {
                "name": "theme_name",
                "type": "string",
                "label": "Theme Name",
                "required": False
            },
            {
                "name": "create_preset",
                "type": "boolean",
                "label": "Create default preset",
                "default": True
            }
        ],
        "actions": [
            {
                "id": "import",
                "label": "Import",
                "primary": True
            },
            {
                "id": "preview",
                "label": "Preview",
                "primary": False
            }
        ]
    }
```

Field types: `string`, `url`, `integer`, `float`, `boolean`, `select`, `textarea`

### Action Handling

```python
async def handle_action(self, action: str, data: dict) -> dict:
    """
    Handle button clicks from the UI.

    Args:
        action: The action ID from ui_schema actions
        data: Form field values {"field_name": value, ...}

    Returns:
        dict with result, or {"error": "message"} on failure
    """
    if action == "import":
        url = data.get("url")
        if not url:
            return {"error": "URL is required"}

        try:
            theme_id = await self._import_from_url(url)
            return {
                "success": True,
                "message": f"Imported theme: {theme_id}",
                "theme_id": theme_id
            }
        except Exception as e:
            return {"error": str(e)}

    return {"error": f"Unknown action: {action}"}
```

---

## Plugin API

Plugins have access to several APIs through the plugin manager.

### Accessing Settings

```python
# Get a setting value
api_key = self.settings.get("api_key", "")

# Settings are passed in __init__ and updated when user changes them
```

### Creating Themes

```python
from pathlib import Path
import json

async def create_theme(self, name: str, audio_files: list[Path]) -> str:
    """Create a new theme with audio files."""
    # Theme directory
    themes_path = Path("/media/sonorium")
    theme_dir = themes_path / name
    theme_dir.mkdir(exist_ok=True)

    # Copy audio files
    for src in audio_files:
        dst = theme_dir / src.name
        shutil.copy(src, dst)

    # Create metadata
    import uuid
    metadata = {
        "id": str(uuid.uuid4()),
        "name": name,
        "description": f"Imported by {self.name}",
        "tracks": {},
        "presets": {},
        "attribution": {
            "source": "My Plugin",
            "imported_by": self.id
        }
    }

    with open(theme_dir / "metadata.json", "w") as f:
        json.dump(metadata, f, indent=2)

    return metadata["id"]
```

### HTTP Requests

```python
import httpx

async def fetch_data(self, url: str) -> dict:
    """Make HTTP requests."""
    async with httpx.AsyncClient() as client:
        response = await client.get(url)
        response.raise_for_status()
        return response.json()
```

### Logging

```python
from sonorium.obs import logger

class MyPlugin(BasePlugin):
    async def handle_action(self, action: str, data: dict):
        logger.info(f"MyPlugin: Handling action {action}")
        logger.debug(f"MyPlugin: Data = {data}")
        logger.error(f"MyPlugin: Something went wrong")
```

---

## Plugin REST API

Manage plugins via HTTP endpoints.

### List Plugins

```
GET /api/plugins
```

**Response:**
```json
[
  {
    "id": "ambient_mixer",
    "name": "Ambient Mixer Importer",
    "version": "1.0.0",
    "description": "Import soundscapes from ambient-mixer.com",
    "enabled": true,
    "has_ui": true
  }
]
```

### Get Plugin Details

```
GET /api/plugins/{plugin_id}
```

### Enable Plugin

```
PUT /api/plugins/{plugin_id}/enable
```

### Disable Plugin

```
PUT /api/plugins/{plugin_id}/disable
```

### Get Plugin Settings

```
GET /api/plugins/{plugin_id}/settings
```

### Update Plugin Settings

```
PUT /api/plugins/{plugin_id}/settings
Content-Type: application/json

{
  "api_key": "new-key",
  "auto_import": false
}
```

### Execute Plugin Action

```
POST /api/plugins/{plugin_id}/action
Content-Type: application/json

{
  "action": "import",
  "data": {
    "url": "https://example.com/soundscape",
    "theme_name": "My Theme"
  }
}
```

**Response:**
```json
{
  "success": true,
  "message": "Imported theme: My Theme",
  "theme_id": "abc-123-def"
}
```

---

## Example: Simple Importer Plugin

Complete example of a plugin that imports themes from a URL:

```python
# /config/sonorium/plugins/simple_importer/plugin.py

from sonorium.plugins.base import BasePlugin
from pathlib import Path
import httpx
import json
import uuid

class SimpleImporterPlugin(BasePlugin):
    id = "simple_importer"
    name = "Simple Importer"
    version = "1.0.0"
    description = "Import themes from JSON URLs"

    def __init__(self, plugin_dir: Path, settings: dict):
        super().__init__(plugin_dir, settings)
        self.themes_path = Path("/media/sonorium")

    def get_ui_schema(self) -> dict:
        return {
            "type": "form",
            "fields": [
                {
                    "name": "url",
                    "type": "url",
                    "label": "Theme JSON URL",
                    "required": True
                }
            ],
            "actions": [
                {"id": "import", "label": "Import", "primary": True}
            ]
        }

    async def handle_action(self, action: str, data: dict) -> dict:
        if action != "import":
            return {"error": f"Unknown action: {action}"}

        url = data.get("url")
        if not url:
            return {"error": "URL is required"}

        try:
            # Fetch theme definition
            async with httpx.AsyncClient() as client:
                resp = await client.get(url)
                resp.raise_for_status()
                theme_data = resp.json()

            # Create theme folder
            name = theme_data.get("name", "Imported Theme")
            theme_dir = self.themes_path / name
            theme_dir.mkdir(exist_ok=True)

            # Download audio files
            for audio_url in theme_data.get("audio_urls", []):
                async with httpx.AsyncClient() as client:
                    resp = await client.get(audio_url)
                    filename = audio_url.split("/")[-1]
                    with open(theme_dir / filename, "wb") as f:
                        f.write(resp.content)

            # Create metadata
            metadata = {
                "id": str(uuid.uuid4()),
                "name": name,
                "description": theme_data.get("description", ""),
                "attribution": {
                    "source": url,
                    "imported_by": self.id
                }
            }
            with open(theme_dir / "metadata.json", "w") as f:
                json.dump(metadata, f, indent=2)

            return {
                "success": True,
                "message": f"Imported: {name}",
                "theme_id": metadata["id"]
            }

        except Exception as e:
            return {"error": str(e)}
```

---

## Built-in Plugin: Ambient Mixer

Sonorium includes the Ambient Mixer plugin for importing soundscapes from [ambient-mixer.com](https://ambient-mixer.com).

### Usage

1. Go to **Settings** → **Plugins**
2. Enable "Ambient Mixer Importer"
3. Paste an Ambient Mixer URL
4. Click **Import**

### What It Does

- Scrapes the Ambient Mixer page for audio sources
- Downloads all audio files
- Creates a theme folder with proper metadata
- Preserves attribution information
- Optionally creates a default preset matching the original mix

---

## Tips for Plugin Development

1. **Handle errors gracefully** - Return `{"error": "message"}` instead of raising exceptions
2. **Use async/await** - Plugin methods are async for non-blocking I/O
3. **Log useful information** - Use the logger for debugging
4. **Validate input** - Check required fields before processing
5. **Include attribution** - When importing content, preserve source information
6. **Test thoroughly** - Plugins run in the addon environment with limited debugging

## Plugin Storage

- **Plugin code:** `/config/sonorium/plugins/{plugin_id}/`
- **Plugin settings:** Stored in main `state.json` under `plugin_settings`
- **Enabled state:** Stored in `state.json` under `enabled_plugins`

Settings persist across addon restarts and updates.
