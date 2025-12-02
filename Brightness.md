# Brightness Plugin

Displays the current screen brightness level with dynamic icons.

> **⚠️ Platform Support**: This plugin only works on **Linux**. macOS is not supported due to system restrictions that prevent accessing brightness information via command-line tools without special permissions.

**🔄 Conditional Plugin**: This plugin automatically detects brightness control availability. On desktop computers without backlight devices, it will not appear in the status bar.

## Features

- 🔆 Dynamic icons based on brightness level
- 📊 Configurable display thresholds
- 🎨 Customizable format and colors
- ⚡ Cached for performance

## Configuration

### Basic Options

| Option | Description | Default |
|--------|-------------|---------|
| `@theme_plugin_brightness_icon` | Icon for brightness display | 🔆 |
| `@theme_plugin_brightness_icon_low` | Icon when brightness < 30% | 🔅 |
| `@theme_plugin_brightness_icon_medium` | Icon when brightness 30-69% | 🔆 |
| `@theme_plugin_brightness_icon_high` | Icon when brightness ≥ 70% | ☀️ |
| `@theme_plugin_brightness_color` | Color for brightness text | `#7aa2f7` |
| `@theme_plugin_brightness_format` | Format string | `{icon} {level}%` |

### Display Conditions

| Option | Description | Values |
|--------|-------------|--------|
| `@theme_plugin_brightness_display_condition` | When to show the plugin | `always`, `le`, `lt`, `ge`, `gt`, `eq`, `ne` |
| `@theme_plugin_brightness_display_threshold` | Threshold value for condition | Number (0-100) |

**Condition Values:**
- `always` - Always display (default)
- `le` - Display when level ≤ threshold
- `lt` - Display when level < threshold
- `ge` - Display when level ≥ threshold
- `gt` - Display when level > threshold
- `eq` - Display when level = threshold
- `ne` - Display when level ≠ threshold

### Advanced Options

| Option | Description | Default |
|--------|-------------|---------|
| `@theme_plugin_brightness_cache_ttl` | Cache duration in seconds | `2` |

## Examples

### Basic Usage

```tmux
set -g @theme_plugins "brightness"
```

### Show Only When Brightness is Low

```tmux
set -g @theme_plugins "brightness"
set -g @theme_plugin_brightness_display_condition "lt"
set -g @theme_plugin_brightness_display_threshold "30"
```

### Custom Format and Colors

```tmux
set -g @theme_plugins "brightness"
set -g @theme_plugin_brightness_format "☀️ {level}%"
set -g @theme_plugin_brightness_color "#f7768e"
```

### Alert When Brightness is Too High

```tmux
set -g @theme_plugins "brightness"
set -g @theme_plugin_brightness_display_condition "ge"
set -g @theme_plugin_brightness_display_threshold "90"
set -g @theme_plugin_brightness_format "⚠️ TOO BRIGHT: {level}%"
```

## Format Placeholders

- `{icon}` - Dynamic icon based on brightness level
- `{level}` - Current brightness percentage (0-100)

## Detection Methods

The plugin tries the following methods in order on Linux:

1. `brightnessctl` - Modern brightness control utility
2. `light` - Lightweight backlight control
3. `xbacklight` - X11 backlight control
4. Direct sysfs reading (`/sys/class/backlight/*/brightness`)

## Platform Support

### Linux ✅

Fully supported. Install one of these tools:

```bash
# Debian/Ubuntu
sudo apt install brightnessctl

# Arch Linux
sudo pacman -S brightnessctl

# Fedora
sudo dnf install brightnessctl
```

Or use `light`:

```bash
# Debian/Ubuntu
sudo apt install light

# Arch Linux
sudo pacman -S light
```

### macOS ❌

**Not supported**. macOS restricts access to display brightness information through private APIs that cannot be accessed via shell scripts, even with third-party tools like `brightness`. The system requires Full Disk Access permissions and uses undocumented APIs that are not suitable for shell-based plugins.

## Troubleshooting

### Plugin Shows Nothing

1. **Check if you're on Linux**: `uname -s` should return `Linux`
2. **Install a brightness tool**: See Platform Support section
3. **Verify permissions**: Some tools require user to be in `video` group
   ```bash
   sudo usermod -a -G video $USER
   ```
4. **Test manually**:
   ```bash
   brightnessctl get
   # or
   light -G
   ```

### Inaccurate Readings

If you have multiple displays, the plugin reads from the first available backlight device. You may need to configure your brightness tool to use a specific device.

## Related Plugins

- [Battery](Battery.md) - Display battery level
- [CPU](CPU.md) - Display CPU usage
- [Memory](Memory.md) - Display memory usage
