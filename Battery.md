# Battery Plugin

Monitor battery charge level and charging status in your status bar.

## Overview

The battery plugin displays your device's battery percentage and charging status. Particularly useful for laptop users to monitor power levels while working.

## Configuration

### Basic Setup

```bash
set -g @theme_plugins 'battery'
```

### Icon

Customize the battery icon:

```bash
# Default
set -g @theme_plugin_battery_icon '󰁹 '

# Alternative icons
set -g @theme_plugin_battery_icon ' '
set -g @theme_plugin_battery_icon '🔋 '
set -g @theme_plugin_battery_icon ' '
```

### Accent Color

Change the accent color:

```bash
# Default: cyan
set -g @theme_plugin_battery_accent_color 'cyan'

# Other colors: red, green, yellow, blue, magenta, white
set -g @theme_plugin_battery_accent_color 'green'
```

### Cache TTL

Adjust update frequency:

```bash
# Default: 10 seconds
set -g @theme_plugin_battery_cache_ttl 10

# More frequent updates
set -g @theme_plugin_battery_cache_ttl 5

# Less frequent (save CPU)
set -g @theme_plugin_battery_cache_ttl 30
```

## Output Format

The plugin displays:
- **Percentage**: Current battery charge (0-100%)
- **Status**: Charging indicator (⚡ when plugged in)

### Examples

```
 85%      # Discharging at 85%
 45% ⚡   # Charging at 45%
 100% ⚡  # Fully charged, plugged in
 12%      # Low battery warning
```

## Platform Support

| Platform | Detection Method | Status |
|----------|-----------------|--------|
| macOS | `pmset -g batt` | ✅ Full |
| Linux | `/sys/class/power_supply/BAT*` | ✅ Full |
| BSD | `apm` | ✅ Full |
| Desktop PC | No battery | ⚠️ Hidden |

**Note**: On desktop systems without a battery, the plugin automatically hides itself.

## Color Coding

The battery percentage color changes based on charge level:

| Level | Color | Indication |
|-------|-------|------------|
| > 80% | Green | Good charge |
| 50-80% | Yellow | Medium charge |
| 20-50% | Orange | Getting low |
| < 20% | Red | Low battery! |

## Conditional Display

The battery plugin is **always visible** when a battery is detected. It shows:
- ✅ When battery is present (laptop, portable device)
- ❌ Automatically hidden on desktop systems without battery

## Complete Example

```bash
# Enable battery plugin
set -g @theme_plugins 'datetime,battery,wifi'

# Custom battery icon
set -g @theme_plugin_battery_icon ' '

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
