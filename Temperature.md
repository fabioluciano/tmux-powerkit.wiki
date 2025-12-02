# Temperature Plugin

Monitor CPU temperature with climate-adaptive thresholds and color-coded indicators.

## Overview

The temperature plugin displays CPU temperature with intelligent color coding based on temperature thresholds. Optimized for tropical climates with higher temperature thresholds for better usability.

**🔄 Conditional Plugin**: This plugin automatically detects temperature sensor availability. On systems without temperature sensors, it will not appear in the status bar.

## Features

- 🌡️ Real-time CPU temperature monitoring
- 🎨 Color-coded temperature indicators
- 🌴 Tropical climate optimized thresholds
- 🔍 Automatic sensor detection (k10temp, coretemp, etc.)
- ⚡ Cached for performance

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@theme_plugin_temperature_icon` | `🌡️` | Temperature icon |
| `@theme_plugin_temperature_accent_color` | `blue7` | Normal temperature color |
| `@theme_plugin_temperature_accent_color_icon` | `blue0` | Normal temperature icon color |
| `@theme_plugin_temperature_warning_color` | `yellow` | Warning temperature color |
| `@theme_plugin_temperature_critical_color` | `red` | Critical temperature color |
| `@theme_plugin_temperature_cache_ttl` | `5` | Cache time in seconds |
| `@theme_plugin_temperature_format` | `{icon} {temp}°C` | Display format |

## Temperature Thresholds

The plugin uses climate-optimized thresholds designed for tropical environments:

- **Normal**: < 75°C (Blue)
- **Warning**: 75°C - 84°C (Yellow)
- **Critical**: ≥ 85°C (Red)

These thresholds are higher than typical defaults to account for higher ambient temperatures in tropical climates.

## Configuration Examples

### Basic Setup

```bash
# Enable temperature plugin
set -g @theme_plugins 'temperature'
```

### Custom Thresholds (Advanced)

```bash
# Custom temperature display
set -g @theme_plugin_temperature_icon '🔥'
set -g @theme_plugin_temperature_format '{icon} {temp}°'

# Custom colors
set -g @theme_plugin_temperature_accent_color 'cyan'
set -g @theme_plugin_temperature_warning_color 'orange'
set -g @theme_plugin_temperature_critical_color 'red1'
```

### Performance Tuning

```bash
# Update every 10 seconds instead of 5
set -g @theme_plugin_temperature_cache_ttl '10'
```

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
   tmux show-option -g @theme_plugins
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
set -g @theme_plugins 'cpu,memory,temperature,loadavg'
```

### Minimal Setup

```bash
set -g @theme_plugins 'datetime,temperature,hostname'
```

### Development Environment

```bash
set -g @theme_plugins 'git,temperature,cpu,memory'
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