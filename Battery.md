# Battery Plugin

Monitor battery charge level and charging status in your status bar.

## Overview

The battery plugin displays your device's battery percentage and charging status. Particularly useful for laptop users to monitor power levels while working.

**🔄 Conditional Plugin**: This plugin automatically detects battery availability. On desktop computers without batteries, it will not appear in the status bar, keeping your display clean and relevant.

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@theme_plugin_battery_icon` | `󰁹` | Default icon |
| `@theme_plugin_battery_icon_charging` | `󰂄` | Icon when charging |
| `@theme_plugin_battery_icon_low` | `󰂃` | Icon when battery is low |
| `@theme_plugin_battery_accent_color` | `blue7` | Default accent color |
| `@theme_plugin_battery_accent_color_icon` | `blue0` | Default icon accent color |
| `@theme_plugin_battery_display_mode` | `percentage` | Display mode: `percentage` or `time` |
| `@theme_plugin_battery_cache_ttl` | `30` | Cache time in seconds |
| `@theme_plugin_battery_display_threshold` | - | Show only when condition is met |
| `@theme_plugin_battery_display_condition` | `always` | Condition: `le`, `lt`, `ge`, `gt`, `eq`, `ne`, `always` |
| `@theme_plugin_battery_warning_threshold` | `50` | Warning threshold (yellow at 50%) |
| `@theme_plugin_battery_critical_threshold` | `30` | Critical threshold (red at 30%) |
| `@theme_plugin_battery_low_threshold` | `30` | Legacy low threshold (use critical_threshold) |
| `@theme_plugin_battery_low_accent_color` | `red` | Color when below low threshold |
| `@theme_plugin_battery_low_accent_color_icon` | `red1` | Icon color when low |

## Configuration Examples

### Basic Setup

```bash
set -g @theme_plugins 'battery'
```

### Custom Icons

```bash
# Alternative icons
set -g @theme_plugin_battery_icon ' '
set -g @theme_plugin_battery_icon_charging '⚡'
set -g @theme_plugin_battery_icon_low ' '
```

### Display Mode

```bash
# Show time remaining instead of percentage
set -g @theme_plugin_battery_display_mode 'time'
```

### Conditional Display

```bash
# Show battery only when below 50%
set -g @theme_plugin_battery_display_threshold '50'
set -g @theme_plugin_battery_display_condition 'le'

# Show battery only when charging
set -g @theme_plugin_battery_display_threshold '100'
set -g @theme_plugin_battery_display_condition 'lt'
```

### Intelligent 3-Tier Thresholds

```bash
# Modern 3-tier threshold system (recommended)
set -g @theme_plugin_battery_warning_threshold '50'   # Yellow warning at 50%
set -g @theme_plugin_battery_critical_threshold '30'  # Red critical at 30%

# Legacy single threshold (still supported)
set -g @theme_plugin_battery_low_threshold '20'
set -g @theme_plugin_battery_low_accent_color 'red'

# Update frequency
set -g @theme_plugin_battery_cache_ttl 10
```

## Output Format

The plugin displays battery percentage or time remaining depending on configuration:

### Percentage Mode (Default)

```
 85%      # Normal level (above 50%)
 45%      # Warning level (50-30%, yellow)
 25%      # Critical level (below 30%, red)
 45% ⚡   # Charging at 45%
 100% ⚡  # Fully charged, plugged in
```

### Time Mode

```
 2:30     # 2 hours 30 minutes remaining
 ...      # Calculating time
 45m      # 45 minutes remaining
```

## Platform Support

| Platform | Detection Method | Status |
|----------|-----------------|--------|
| macOS | `pmset -g batt` | ✅ Full |
| Linux | `/sys/class/power_supply/BAT*` | ✅ Full |
| WSL | `/sys/class/power_supply/` | ✅ Full |
| BSD | `apm` | ✅ Full |
| Termux | `termux-battery-status` | ✅ Full |
| Desktop PC | No battery | ⚠️ Hidden |

**Note**: On desktop systems without a battery, the plugin automatically hides itself.

## Dynamic Behavior

### Charging State

When plugged in and charging:
- Icon changes to `@theme_plugin_battery_icon_charging` (default: `󰂄`)
- Charging indicator shows in percentage mode
- Low threshold colors do not apply while charging

### Intelligent 3-Tier System

The battery plugin now features an intelligent 3-tier threshold system:

**Normal Level (>50%)**:
- Default theme colors
- No warnings

**Warning Level (50-30%)**:
- Yellow background color indicates approaching low battery
- Triggered by `@theme_plugin_battery_warning_threshold` (default: 50%)

**Critical Level (<30%)**:
- Red background color indicates critical battery level  
- Icon changes to `@theme_plugin_battery_icon_low` (default: `󰂃`)
- Triggered by `@theme_plugin_battery_critical_threshold` (default: 30%)
- Visual urgency to charge device immediately

**Legacy Support**: The old `@theme_plugin_battery_low_threshold` option is still supported for backward compatibility.

## Complete Example

```bash
# Enable battery plugin
set -g @theme_plugins 'datetime,battery,wifi'

# Show battery only when below 60%
set -g @theme_plugin_battery_display_condition 'le'
set -g @theme_plugin_battery_display_threshold '60'

# Custom icons
set -g @theme_plugin_battery_icon ' '
set -g @theme_plugin_battery_icon_charging '⚡'
set -g @theme_plugin_battery_icon_low ' '

# Show time remaining instead of percentage
set -g @theme_plugin_battery_display_mode 'time'

# Low battery at 15%
set -g @theme_plugin_battery_low_threshold '15'
set -g @theme_plugin_battery_low_accent_color 'red'

# Green accent color
set -g @theme_plugin_battery_accent_color 'green'

# Update every 15 seconds
set -g @theme_plugin_battery_cache_ttl 15
```

## Troubleshooting

### Battery not showing

1. **Verify battery exists**:
   ```bash
   # macOS
   pmset -g batt
   
   # Linux
   cat /sys/class/power_supply/BAT0/capacity
   ```

2. **Check plugin is enabled**:
   ```bash
   tmux show-options -g | grep @theme_plugins
   ```

3. **Test directly**:
   ```bash
   ~/.tmux/plugins/tmux-tokyo-night/src/plugin/battery.sh
   ```

### Incorrect percentage

- **Linux**: Verify the correct battery path in `/sys/class/power_supply/`
- **macOS**: Ensure `pmset` command is available
- **All**: Try reducing cache TTL for more frequent updates

### Charging status not updating

- Reduce `cache_ttl` to a lower value (e.g., 5 seconds)
- The charging status should update within the cache window

## Performance

- **Update frequency**: Configurable via `cache_ttl` (default: 10s)
- **Cache**: Cached to avoid constant system calls
- **CPU impact**: Very low (simple file read or system command)

## Tips

1. **Balance updates**: 10-15 seconds is a good balance between accuracy and performance
2. **Watch for low battery**: The red color warns you when charge is critical
3. **Charging indicator**: The ⚡ symbol clearly shows when plugged in
4. **Desktop users**: Plugin auto-hides on systems without batteries

## Related

- [Quick Start](Quick-Start) - Basic setup examples
- [WiFi Plugin](WiFi) - Monitor network connectivity
- [Performance & Caching](Performance-Caching) - Optimize cache settings
