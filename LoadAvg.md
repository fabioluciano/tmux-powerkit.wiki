# LoadAvg Plugin

Monitor system load average in your status bar.

## Overview

The LoadAvg plugin displays system load average (1, 5, or 15-minute intervals). Shows how many processes are waiting for CPU time, useful for monitoring system performance.

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@theme_plugin_loadavg_icon` | `󰊚` | Default icon |
| `@theme_plugin_loadavg_accent_color` | `blue7` | Default accent color |
| `@theme_plugin_loadavg_accent_color_icon` | `blue0` | Default icon accent color |
| `@theme_plugin_loadavg_format` | `1` | Display format: `1`, `5`, `15`, or `all` |
| `@theme_plugin_loadavg_cache_ttl` | `5` | Cache time in seconds |
| `@theme_plugin_loadavg_display_condition` | `always` | Condition: `le`, `lt`, `ge`, `gt`, `eq`, `ne`, `always` |
| `@theme_plugin_loadavg_display_threshold` | - | Show only when condition is met |
| `@theme_plugin_loadavg_warning_threshold_multiplier` | `2` | Warning at 2x CPU cores |
| `@theme_plugin_loadavg_critical_threshold_multiplier` | `4` | Critical at 4x CPU cores |
| `@theme_plugin_loadavg_warning_threshold` | - | Override multiplier with absolute value |
| `@theme_plugin_loadavg_critical_threshold` | - | Override multiplier with absolute value |
| `@theme_plugin_loadavg_warning_accent_color` | `yellow` | Color for warning level |
| `@theme_plugin_loadavg_warning_accent_color_icon` | `orange` | Icon color for warning |
| `@theme_plugin_loadavg_critical_accent_color` | `red` | Color for critical level |
| `@theme_plugin_loadavg_critical_accent_color_icon` | `red1` | Icon color for critical |

## Configuration Examples

### Basic Setup

```bash
set -g @theme_plugins 'loadavg'
```

### Display Format

```bash
# 1-minute average (default)
set -g @theme_plugin_loadavg_format '1'

# 5-minute average
set -g @theme_plugin_loadavg_format '5'

# 15-minute average
set -g @theme_plugin_loadavg_format '15'

# All three: "1.5 2.1 1.8"
set -g @theme_plugin_loadavg_format 'all'
```

### Conditional Display

```bash
# Show only when load > 2.0
set -g @theme_plugin_loadavg_display_threshold '2'
set -g @theme_plugin_loadavg_display_condition 'gt'

# Show only when load < 1.0 (low load monitoring)
set -g @theme_plugin_loadavg_display_threshold '1'
set -g @theme_plugin_loadavg_display_condition 'le'
```

### Custom Thresholds

```bash
# Using multiplier (default: 2x and 4x CPU cores)
set -g @theme_plugin_loadavg_warning_threshold_multiplier '3'
set -g @theme_plugin_loadavg_critical_threshold_multiplier '5'

# Using absolute values (4-core system)
set -g @theme_plugin_loadavg_warning_threshold '8'   # Warning at 8.0
set -g @theme_plugin_loadavg_critical_threshold '12' # Critical at 12.0
```

### Custom Icon and Colors

```bash
set -g @theme_plugin_loadavg_icon '󰊚'
set -g @theme_plugin_loadavg_accent_color 'blue'
```

### Update Frequency

```bash
# More frequent updates
set -g @theme_plugin_loadavg_cache_ttl 2

# Less frequent
set -g @theme_plugin_loadavg_cache_ttl 10
```

## Output Format

```
󰊚 1.5       # 1-minute load average
󰊚 0.8       # Low load
󰊚 4.2       # High load
󰊚 1.5 2.1 1.8  # All three intervals
```

## Understanding Load Average

### Interpretation

- **Load = Number of CPU cores**: System is fully utilized
- **Load < Cores**: System has spare capacity
- **Load > Cores**: Processes are waiting for CPU time

### Examples (4-core system)

| Load | Status | Description |
|------|--------|-------------|
| 1.0 | Low | 25% utilized |
| 4.0 | Full | 100% utilized |
| 8.0 | High | Processes waiting |
| 12.0 | Critical | Significant backlog |

### Time Intervals

- **1-minute**: Current/immediate load
- **5-minute**: Short-term trend
- **15-minute**: Long-term trend

## Dynamic Behavior

### Warning State

When load exceeds warning threshold (default: 2x CPU cores):
- Accent color changes to warning color
- Indicates moderate system load

### Critical State

When load exceeds critical threshold (default: 4x CPU cores):
- Accent color changes to critical color
- Urgent indicator of system overload

## Platform Support

| Platform | Detection Method | Status |
|----------|-----------------|--------|
| macOS | `sysctl -n vm.loadavg` | ✅ Full |
| Linux | `/proc/loadavg` | ✅ Full |
| BSD | `sysctl vm.loadavg` | ✅ Full |

## Complete Example

```bash
# Enable load average monitoring
set -g @theme_plugins 'cpu,memory,loadavg'

# Show 5-minute average
set -g @theme_plugin_loadavg_format '5'

# Show only when load > 3.0
set -g @theme_plugin_loadavg_display_condition 'gt'
set -g @theme_plugin_loadavg_display_threshold '3'

# Custom thresholds for 8-core system
set -g @theme_plugin_loadavg_warning_threshold '12'   # Warning at 1.5x cores
set -g @theme_plugin_loadavg_critical_threshold '20'  # Critical at 2.5x cores

# Custom colors
set -g @theme_plugin_loadavg_accent_color 'blue'
set -g @theme_plugin_loadavg_warning_accent_color 'yellow'
set -g @theme_plugin_loadavg_critical_accent_color 'red'

# Update every 3 seconds
set -g @theme_plugin_loadavg_cache_ttl 3
```

## Troubleshooting

### LoadAvg not showing

1. **Test directly**:
   ```bash
   ~/.tmux/plugins/tmux-tokyo-night/src/plugin/loadavg.sh
   ```

2. **Check system load**:
   ```bash
   # Linux/macOS
   uptime
   ```

3. **Verify threshold settings**:
   - If using `display_condition`, ensure condition is met

## Tips

1. **Combine with CPU**: Use both LoadAvg and CPU for complete picture
2. **Choose right interval**: 1-min for real-time, 15-min for trends
3. **Set appropriate thresholds**: Consider your system's normal load patterns
4. **Conditional display**: Hide during normal load, show when busy
5. **Know your core count**: Thresholds should be relative to CPU cores

## Related

- [CPU Plugin](CPU) - Monitor processor usage percentage
- [Memory Plugin](Memory) - Monitor RAM usage
- [Performance & Caching](Performance-Caching) - Optimize cache settings
