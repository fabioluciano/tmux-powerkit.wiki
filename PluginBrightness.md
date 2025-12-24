# Plugin: brightness

Display screen brightness level with multi-monitor support and context-aware icons.

## Screenshot

```
 65%    # Medium brightness
 25%    # Low brightness
 95%    # High brightness
 50% | 80%  # Multiple displays
```

## Requirements

| Property | Value |
|----------|-------|
| **Platform** | macOS (Intel & Apple Silicon), Linux |
| **Dependencies** | `ioreg` (macOS built-in), `BetterDisplay` (recommended for Apple Silicon), `brightnessctl`/`light`/`xbacklight` (Linux optional), `/sys/class/backlight` (Linux) |
| **Content Type** | dynamic |
| **Presence** | conditional |

## Installation

```bash
# macOS Intel - uses built-in ioreg (no installation needed)

# macOS Apple Silicon - BetterDisplay recommended for accurate values
# Download from: https://betterdisplay.pro
# Or use Homebrew:
brew install --cask betterdisplay

# Linux (Debian/Ubuntu)
sudo apt install brightnessctl

# Linux (Arch)
sudo pacman -S brightnessctl

# Linux (Fedora)
sudo dnf install brightnessctl
```

## Quick Start

```bash
# Enable plugin
set -g @powerkit_plugins "brightness"
```

## Configuration Example

```bash
# Enable plugin
set -g @powerkit_plugins "brightness"

# Display selection (macOS with BetterDisplay only)
set -g @powerkit_plugin_brightness_display "builtin"  # builtin, external, all, Display:N
set -g @powerkit_plugin_brightness_separator " | "

# Display options
set -g @powerkit_plugin_brightness_show_percentage "true"

# Icons (context-aware based on brightness level)
set -g @powerkit_plugin_brightness_icon ""           # High brightness (>70%)
set -g @powerkit_plugin_brightness_icon_medium ""    # Medium brightness (30-70%)
set -g @powerkit_plugin_brightness_icon_low ""       # Low brightness (<30%)

# Cache duration (seconds)
set -g @powerkit_plugin_brightness_cache_ttl "5"

# Show only on threshold (if brightness is low/high)
set -g @powerkit_plugin_brightness_show_only_on_threshold "false"
```

## Options Reference

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_plugin_brightness_display` | string | `builtin` | Display selection: `builtin`, `external`, `all`, or `Display:N` (macOS BetterDisplay only) |
| `@powerkit_plugin_brightness_separator` | string | ` \| ` | Separator when showing multiple displays |
| `@powerkit_plugin_brightness_show_percentage` | bool | `true` | Show percentage symbol (%) |
| `@powerkit_plugin_brightness_icon` | icon | `` | Icon for high brightness (>70%) |
| `@powerkit_plugin_brightness_icon_medium` | icon | `` | Icon for medium brightness (30-70%) |
| `@powerkit_plugin_brightness_icon_low` | icon | `` | Icon for low brightness (<30%) |
| `@powerkit_plugin_brightness_cache_ttl` | number | `5` | Cache duration in seconds |
| `@powerkit_plugin_brightness_show_only_on_threshold` | bool | `false` | Only show when warning or critical threshold exceeded |

## States

| State | Condition | Visibility |
|-------|-----------|------------|
| `active` | Brightness value available | Visible |
| `inactive` | No brightness control detected | Hidden |

## Health Levels

| Level | Condition | Color |
|-------|-----------|-------|
| `ok` | Always | Green |

## Context Values

| Context | Description | Brightness Range |
|---------|-------------|------------------|
| `low` | Low brightness | < 30% |
| `medium` | Medium brightness | 30-70% |
| `high` | High brightness | > 70% |

## Platform-Specific Notes

### macOS Intel

- Uses built-in `ioreg` command
- Reads from `AppleBacklight` or `IODisplayParameters`
- Works with internal displays only
- Accurate real-time values

### macOS Apple Silicon

- **BetterDisplay recommended** for accurate values
- Built-in `ioreg` may report stale values on Apple Silicon
- Supports both internal and external displays via BetterDisplay
- Falls back to `ioreg` if BetterDisplay not available

### Linux

Multiple detection methods (in order of preference):

1. **sysfs** (`/sys/class/backlight`) - Most reliable, no tools needed
2. **brightnessctl** - User-friendly CLI tool
3. **light** - Alternative CLI tool
4. **xbacklight** - X11-based (legacy)

## Display Selection (macOS with BetterDisplay)

| Mode | Description | Example |
|------|-------------|---------|
| `builtin` | Built-in display only (default) | ` 65%` |
| `external` | External monitors only | ` 80%` |
| `all` | All displays with brightness control | ` 65% \| 80%` |
| `Display:N` | Specific display by ID (N = BetterDisplay ID) | ` 75%` |

## Examples

### Minimal Configuration

```bash
set -g @powerkit_plugins "brightness"
```

### Show All Displays

```bash
set -g @powerkit_plugins "brightness"
set -g @powerkit_plugin_brightness_display "all"
set -g @powerkit_plugin_brightness_separator " · "
```

### External Display Only

```bash
set -g @powerkit_plugins "brightness"
set -g @powerkit_plugin_brightness_display "external"
```

### Custom Icons

```bash
set -g @powerkit_plugins "brightness"
set -g @powerkit_plugin_brightness_icon "☀"
set -g @powerkit_plugin_brightness_icon_medium "⛅"
set -g @powerkit_plugin_brightness_icon_low "🌙"
```

### No Percentage Symbol

```bash
set -g @powerkit_plugins "brightness"
set -g @powerkit_plugin_brightness_show_percentage "false"
```

## Troubleshooting

### Brightness Not Detected (macOS)

1. Check if display supports brightness control:
   ```bash
   ioreg -c AppleBacklight
   ioreg -r -k IODisplayParameters
   ```

2. For Apple Silicon, install BetterDisplay:
   ```bash
   brew install --cask betterdisplay
   ```

3. Verify BetterDisplay preferences are accessible:
   ```bash
   defaults read pro.betterdisplay.BetterDisplay
   ```

### Brightness Not Detected (Linux)

1. Check for backlight devices:
   ```bash
   ls /sys/class/backlight/
   ```

2. Try brightnessctl:
   ```bash
   brightnessctl get
   ```

3. Verify permissions (sysfs usually requires no special permissions):
   ```bash
   cat /sys/class/backlight/*/brightness
   ```

### Stale Values (macOS Apple Silicon)

- `ioreg` may cache values on Apple Silicon
- Install **BetterDisplay** for real-time accurate readings
- BetterDisplay uses its own monitoring system that updates immediately

### External Monitor Not Showing

1. Ensure BetterDisplay is installed and running
2. Check that external display has brightness control (DDC)
3. Verify display appears in BetterDisplay settings
4. Use `display="all"` or `display="external"`

### Multiple Displays Not Working

- Only works with BetterDisplay on macOS
- Linux shows first active backlight device only (sysfs limitation)
- Use `display="all"` to enable multi-display mode

## Related Plugins

- [PluginVolume](PluginVolume) - System volume control
- [PluginBattery](PluginBattery) - Battery level monitoring
- [PluginCamera](PluginCamera) - Camera usage indicator
- [PluginMicrophone](PluginMicrophone) - Microphone mute status
