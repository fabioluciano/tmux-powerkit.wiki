# Brightness Plugin

Displays the current screen brightness level with dynamic icons.

> **⚠️ Platform Support**: This plugin only works on **Linux**. macOS is not supported due to system restrictions that prevent accessing brightness information via command-line tools without special permissions.

**🔄 Conditional Plugin**: This plugin automatically detects brightness control availability. On desktop computers without backlight devices, it will not appear in the status bar.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `brightnessctl` or `xbacklight` | At least one (Linux) | Brightness control utility for Linux |

Note: On Linux, the plugin tries `brightnessctl`, `light`, `xbacklight`, or direct sysfs reading.

## Features

- 🔆 Dynamic icons based on brightness level
- 📊 Configurable display thresholds
- 🎨 Customizable format and colors
- ⚡ Cached for performance

## Configuration

### Basic Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_brightness_icon` | `󰤞` | Default icon for brightness |
| `@powerkit_plugin_brightness_icon_low` | `󰤚` | Icon when brightness < 30% |
| `@powerkit_plugin_brightness_icon_medium` | `󰤝` | Icon when brightness 30-69% |
| `@powerkit_plugin_brightness_icon_high` | `󰤞` | Icon when brightness ≥ 70% |
| `@powerkit_plugin_brightness_accent_color` | `secondary` | Accent color |
| `@powerkit_plugin_brightness_accent_color_icon` | `active` | Icon accent color |
| `@powerkit_plugin_brightness_cache_ttl` | `10` | Cache duration in seconds |

## Examples

### Basic Usage

```bash
set -g @powerkit_plugins "brightness"
```

### Custom Icons

```bash
set -g @powerkit_plugins "brightness"
set -g @powerkit_plugin_brightness_icon_low "🔅"
set -g @powerkit_plugin_brightness_icon_medium "🔆"
set -g @powerkit_plugin_brightness_icon_high "☀️"
```

### Custom Colors

```bash
set -g @powerkit_plugins "brightness"
set -g @powerkit_plugin_brightness_accent_color "warning"
set -g @powerkit_plugin_brightness_accent_color_icon "warning-strong"
```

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
