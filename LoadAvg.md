# LoadAvg Plugin

Monitor system load average in your status bar.

## Overview

The LoadAvg plugin displays system load average (1, 5, or 15-minute intervals). Shows how many processes are waiting for CPU time, useful for monitoring system performance.

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_loadavg_icon` | `󱦟` | Default icon |
| `@powerkit_plugin_loadavg_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_loadavg_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_loadavg_format` | `1` | Display format: `1`, `5`, `15`, or `all` |
| `@powerkit_plugin_loadavg_cache_ttl` | `10` | Cache time in seconds |
| `@powerkit_plugin_loadavg_warning_threshold_multiplier` | `2` | Warning at 2x CPU cores |
| `@powerkit_plugin_loadavg_critical_threshold_multiplier` | `4` | Critical at 4x CPU cores |
| `@powerkit_plugin_loadavg_warning_accent_color` | `warning` | Color for warning level |
| `@powerkit_plugin_loadavg_warning_accent_color_icon` | `warning` | Icon color for warning |
| `@powerkit_plugin_loadavg_critical_accent_color` | `error` | Color for critical level |
| `@powerkit_plugin_loadavg_critical_accent_color_icon` | `error` | Icon color for critical |
| `@powerkit_plugin_loadavg_display_condition` | `always` | Condição para exibir o plugin (`always`, `gt`, `lt`, `le`, `ge`, `eq`, `ne`) |
| `@powerkit_plugin_loadavg_display_threshold` |  | Valor de referência para a condição de exibição |

## Configuration Examples

### Basic Setup

```bash
set -g @powerkit_plugins 'loadavg'
```

### Display Format

```bash
# 1-minute average (default)
set -g @powerkit_plugin_loadavg_format '1'

# 5-minute average
set -g @powerkit_plugin_loadavg_format '5'

# 15-minute average
set -g @powerkit_plugin_loadavg_format '15'

# All three: "1.5 2.1 1.8"
set -g @powerkit_plugin_loadavg_format 'all'
```

### Conditional Display

```bash
# Show only when load > 2.0
set -g @powerkit_plugin_loadavg_display_threshold '2'
set -g @powerkit_plugin_loadavg_display_condition 'gt'

# Show only when load < 1.0 (low load monitoring)
set -g @powerkit_plugin_loadavg_display_threshold '1'
set -g @powerkit_plugin_loadavg_display_condition 'le'
```

### Custom Thresholds

```bash
# Using multiplier (default: 2x and 4x CPU cores)
set -g @powerkit_plugin_loadavg_warning_threshold_multiplier '3'
set -g @powerkit_plugin_loadavg_critical_threshold_multiplier '5'

# Using absolute values (4-core system)
set -g @powerkit_plugin_loadavg_warning_threshold '8'   # Warning at 8.0
set -g @powerkit_plugin_loadavg_critical_threshold '12' # Critical at 12.0
```

### Custom Icon and Colors

```bash
set -g @powerkit_plugin_loadavg_icon '󰊚'
set -g @powerkit_plugin_loadavg_accent_color 'primary'
```

### Update Frequency

```bash
# More frequent updates
set -g @powerkit_plugin_loadavg_cache_ttl 2

# Less frequent
set -g @powerkit_plugin_loadavg_cache_ttl 10
```

## Output Format

```

### Exemplo: Exibir apenas quando load > 2.0

```bash
# Só mostra o plugin quando o load médio está acima de 2.0
set -g @powerkit_plugin_loadavg_display_condition 'gt'
set -g @powerkit_plugin_loadavg_display_threshold '2.0'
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
set -g @powerkit_plugins 'cpu,memory,loadavg'

# Show 5-minute average
set -g @powerkit_plugin_loadavg_format '5'

# Show only when load > 3.0
set -g @powerkit_plugin_loadavg_display_condition 'gt'
set -g @powerkit_plugin_loadavg_display_threshold '3'

# Custom thresholds for 8-core system
set -g @powerkit_plugin_loadavg_warning_threshold '12'   # Warning at 1.5x cores
set -g @powerkit_plugin_loadavg_critical_threshold '20'  # Critical at 2.5x cores

# Custom colors
set -g @powerkit_plugin_loadavg_accent_color 'primary'
set -g @powerkit_plugin_loadavg_warning_accent_color 'warning'
set -g @powerkit_plugin_loadavg_critical_accent_color 'error'

# Update every 3 seconds
set -g @powerkit_plugin_loadavg_cache_ttl 3
```

## Troubleshooting

### LoadAvg not showing

1. **Test directly**:
   ```bash
   ~/.tmux/plugins/tmux-powerkit/src/plugin/loadavg.sh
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
