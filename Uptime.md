# Uptime Plugin

Display system uptime in your status bar with smart formatting.

## Overview

The uptime plugin shows how long your system has been running since the last boot. It automatically formats the display to show the most relevant time units (days, hours, minutes) and provides a clean, readable format that adapts to different uptime lengths.

**🔄 Universal**: Works on all Unix-like systems without external dependencies.

## Features

- **Smart Formatting**: Automatically shows relevant time units (days/hours, hours/minutes, or just minutes)
- **Adaptive Display**: Format changes based on uptime length for optimal readability  
- **Lightweight**: Uses built-in system commands with minimal resource usage
- **Caching**: Configurable cache TTL to balance accuracy with performance

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_uptime_icon` | `` | Icon for uptime display |
| `@powerkit_plugin_uptime_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_uptime_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_uptime_cache_ttl` | `300` | Cache time in seconds (5 minutes) |

## Configuration Examples

### Basic Setup

```bash
set -g @powerkit_plugins 'uptime'
```

### Custom Icon

```bash
# Use different icon
set -g @powerkit_plugin_uptime_icon '🕐'

# Or use text
set -g @powerkit_plugin_uptime_icon 'UP'
```

### Custom Colors

```bash
# Green theme for uptime
set -g @powerkit_plugin_uptime_accent_color 'success'
set -g @powerkit_plugin_uptime_accent_color_icon 'success'
```

### Faster Updates

```bash
# Update every 30 seconds for more precision
set -g @powerkit_plugin_uptime_cache_ttl '30'
```

## Status Bar Display Examples

The uptime display automatically adapts based on system uptime:

### Short Uptimes (Less than 1 hour)
```
⏱️ 45m      # 45 minutes
⏱️ 12m      # 12 minutes
```

### Medium Uptimes (Hours but less than 1 day)  
```
⏱️ 5h 23m   # 5 hours 23 minutes
⏱️ 12h 45m  # 12 hours 45 minutes
```

### Long Uptimes (Days)
```
⏱️ 2d 8h    # 2 days 8 hours
⏱️ 15d 3h   # 15 days 3 hours
⏱️ 127d 12h # 127 days 12 hours
```

### Custom Icon
```
🕐 3d 14h   # Custom clock icon
UP 1d 6h    # Text-based icon
```

## Uptime Format Logic

The plugin uses intelligent formatting rules:

| System Uptime | Display Format | Example |
|---------------|----------------|---------|
| < 1 hour | `Xm` | `45m` |
| 1-23 hours | `Xh Ym` | `5h 23m` |
| ≥ 1 day | `Xd Yh` | `2d 8h` |

This ensures the display is always concise while providing the most relevant information.

## System Requirements

### All Unix-like Systems
- **uptime command**: Available on Linux, macOS, BSD, etc.
- **No external dependencies**: Uses built-in commands only

## Use Cases

### Server Monitoring
Track server stability and reboot frequency:
```bash
# Use green for stable servers
set -g @powerkit_plugin_uptime_accent_color 'success'
```

### Development Environments
Monitor development machine stability:
```bash
# More frequent updates for development
set -g @powerkit_plugin_uptime_cache_ttl '30'
```

### System Administration
Quick uptime reference during maintenance:
```bash
# Clear visual indicator
set -g @powerkit_plugin_uptime_icon '⬆️'
```

## Troubleshooting

### No Uptime Shown

1. **Test uptime command**:
   ```bash
   # Test system uptime command
   uptime
   
   # Check /proc/uptime (Linux)
   cat /proc/uptime
   
   # Check sysctl (macOS/BSD)
   sysctl -n kern.boottime
   ```

2. **Test plugin directly**:
   ```bash
   ~/.config/tmux/plugins/tmux-powerkit/src/plugin/uptime.sh
   ```

### Uptime Format Issues

The plugin handles different uptime command outputs across systems. If you see parsing issues:

1. **Check your uptime output format**:
   ```bash
   uptime
   # Should show something like:
   # "up 2 days, 8:45, 1 user, load average: 0.1, 0.2, 0.3"
   ```

2. **Test with different systems**:
   - Linux: Uses `/proc/uptime`
   - macOS: Uses `sysctl kern.boottime`
   - Others: Falls back to parsing `uptime` command

### Updates Too Slow/Fast

Adjust cache TTL based on your needs:
```bash
# For servers (less frequent updates)
set -g @powerkit_plugin_uptime_cache_ttl '300'  # 5 minutes

# For monitoring (more frequent updates)  
set -g @powerkit_plugin_uptime_cache_ttl '10'   # 10 seconds
```

## Advanced Usage

### Uptime Thresholds

While the plugin doesn't have built-in threshold colors, you can create visual cues:

```bash
# Different colors for different environments
set -g @powerkit_plugin_uptime_accent_color 'success'  # Production (should be high)
set -g @powerkit_plugin_uptime_accent_color 'warning' # Staging
set -g @powerkit_plugin_uptime_accent_color 'primary'   # Development (reboots OK)
```

### Combined with Other System Info

Uptime pairs well with other system monitoring plugins:
```bash
set -g @powerkit_plugins 'hostname,uptime,loadavg,memory'
```

### Maintenance Scheduling

Use uptime to plan maintenance windows:
- High uptime = may need reboot for updates
- Low uptime = recently rebooted/updated

## Comparison with System Commands

| Command | Purpose | Plugin Advantage |
|---------|---------|------------------|
| `uptime` | Full system info | Clean, formatted display |
| `w` | Users and uptime | Just uptime, themed |
| `who -b` | Last boot time | Relative time since boot |

## Related Documentation

- [Hostname](Hostname.md) - System hostname display
- [LoadAvg](LoadAvg.md) - System load monitoring  
- [Plugin System Overview](Plugin-System-Overview.md)
- [Custom Colors Theming](Custom-Colors-Theming.md)
- [Performance Caching](Performance-Caching.md)