# Temperature Plugin

Monitor CPU temperature with climate-adaptive thresholds and color-coded indicators.

## Overview

The temperature plugin displays CPU temperature with intelligent color coding based on temperature thresholds. Optimized for tropical climates with higher temperature thresholds for better usability.

**🔄 Conditional Plugin**: This plugin automatically detects temperature sensor availability. On systems without temperature sensors, it will not appear in the status bar.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `sensors` (Linux) | Yes (Linux) | lm-sensors for reading temperature data |
| `osx-cpu-temp` (macOS) | No (macOS) | Optional macOS temperature monitoring (not officially supported) |

## Features

- 🌡️ Real-time CPU temperature monitoring
- 🎨 Color-coded temperature indicators
- 🌴 Tropical climate optimized thresholds
- 🔍 Automatic sensor detection (k10temp, coretemp, etc.)
- ⚡ Cached for performance

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_temperature_icon` | `` | Temperature icon |
| `@powerkit_plugin_temperature_icon_hot` | `` | Hot temperature icon |
| `@powerkit_plugin_temperature_accent_color` | `secondary` | Normal temperature color |
| `@powerkit_plugin_temperature_accent_color_icon` | `active` | Normal temperature icon color |
| `@powerkit_plugin_temperature_unit` | `C` | Temperature unit: `C` or `F` |
| `@powerkit_plugin_temperature_source` | `cpu` | Temperature source |
| `@powerkit_plugin_temperature_cache_ttl` | `10` | Cache time in seconds |
| `@powerkit_plugin_temperature_warning_threshold` | `60` | Warning temperature threshold |
| `@powerkit_plugin_temperature_critical_threshold` | `80` | Critical temperature threshold |
| `@powerkit_plugin_temperature_hide_below_threshold` | `` | Hide plugin below this temp (empty = always show) |
| `@powerkit_plugin_temperature_warning_accent_color` | `warning` | Warning temperature color |
| `@powerkit_plugin_temperature_warning_accent_color_icon` | `warning-strong` | Warning icon color |
| `@powerkit_plugin_temperature_critical_accent_color` | `error` | Critical temperature color |
| `@powerkit_plugin_temperature_critical_accent_color_icon` | `error-strong` | Critical icon color |

## Temperature Thresholds

The plugin uses configurable thresholds:

- **Normal**: < 60°C (default accent color)
- **Warning**: 60°C - 79°C (warning color)
- **Critical**: ≥ 80°C (error color)

You can customize these thresholds based on your environment:

## Configuration Examples

### Basic Setup

```bash
# Enable temperature plugin
set -g @powerkit_plugins 'temperature'
```

### Custom Thresholds (Advanced)

```bash
# Custom temperature display
set -g @powerkit_plugin_temperature_icon '🔥'
set -g @powerkit_plugin_temperature_format '{icon} {temp}°'

# Custom colors
set -g @powerkit_plugin_temperature_accent_color 'info'
set -g @powerkit_plugin_temperature_warning_color 'warning-strong'
set -g @powerkit_plugin_temperature_critical_color 'error-strong'
```

### Performance Tuning

```bash
# Update every 10 seconds instead of 5
set -g @powerkit_plugin_temperature_cache_ttl '10'
```

### Alert Mode (Show Only When Hot)

```bash
# Hide temperature below 50°C, show only as overheating alert
set -g @powerkit_plugin_temperature_hide_below_threshold '50'

# Or use the warning threshold to only show when concerning
set -g @powerkit_plugin_temperature_hide_below_threshold '60'
```

This is useful if you only want to see temperature when it requires attention.

## Platform Support

| Platform | Support | Sensors |
|----------|---------|---------|
| **Linux** | ✅ Full | k10temp, coretemp, hwmon |
| **macOS** | ❌ | Not available |
| **BSD** | ⚠️ Limited | Depends on sensor availability |

## Sensor Detection

The plugin automatically detects available temperature sensors:

1. **AMD CPUs**: Uses `k10temp` driver
2. **Intel CPUs**: Uses `coretemp` driver  
3. **Generic**: Falls back to available hwmon sensors

## Troubleshooting

### Temperature Not Showing

1. **Check sensor availability**:
   ```bash
   ls /sys/class/hwmon/*/temp*_input
   ```

2. **Verify sensor permissions**:
   ```bash
   cat /sys/class/hwmon/hwmon*/temp1_input
   ```

3. **Check plugin type**:
   ```bash
   # Plugin should be conditional
   tmux show-option -g @powerkit_plugins
   ```

### High Temperature Warnings

If you're consistently seeing warning/critical colors:

1. **Check actual temperature**:
   ```bash
   sensors
   ```

2. **Verify cooling system**:
   - Clean dust from fans and vents
   - Check thermal paste application
   - Monitor CPU load

3. **Adjust thresholds if needed** (for extreme climates):
   - Modify temperature.sh thresholds
   - Consider additional cooling solutions

## Integration Examples

### With System Monitoring

```bash
set -g @powerkit_plugins 'cpu,memory,temperature,loadavg'
```

### Minimal Setup

```bash
set -g @powerkit_plugins 'datetime,temperature,hostname'
```

### Development Environment

```bash
set -g @powerkit_plugins 'git,temperature,cpu,memory'
```

## Related Plugins

- [CPU Plugin](CPU) - CPU usage monitoring
- [Memory Plugin](Memory) - RAM usage monitoring
- [LoadAvg Plugin](LoadAvg) - System load monitoring

## Technical Details

- **Sensor Path**: `/sys/class/hwmon/*/temp1_input`
- **Update Frequency**: Every 5 seconds (configurable)
- **Temperature Format**: Celsius only
- **Precision**: 1°C resolution