# CPU Plugin

Monitor CPU usage percentage in your status bar.

## Overview

The CPU plugin displays current CPU utilization as a percentage. Useful for monitoring system load and identifying resource-intensive processes.

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@theme_plugin_cpu_icon` | `` | Default icon |
| `@theme_plugin_cpu_accent_color` | `blue7` | Default accent color |
| `@theme_plugin_cpu_accent_color_icon` | `blue0` | Default icon accent color |
| `@theme_plugin_cpu_cache_ttl` | `2` | Cache time in seconds |
| `@theme_plugin_cpu_display_condition` | `always` | Condition: `le`, `lt`, `ge`, `gt`, `eq`, `ne`, `always` |
| `@theme_plugin_cpu_display_threshold` | - | Show only when condition is met |
| `@theme_plugin_cpu_warning_threshold` | `70` | Warning level (%) |
| `@theme_plugin_cpu_critical_threshold` | `90` | Critical level (%) |
| `@theme_plugin_cpu_warning_accent_color` | `yellow` | Color for warning level |
| `@theme_plugin_cpu_warning_accent_color_icon` | `orange` | Icon color for warning |
| `@theme_plugin_cpu_critical_accent_color` | `red` | Color for critical level |
| `@theme_plugin_cpu_critical_accent_color_icon` | `red1` | Icon color for critical |

## Configuration Examples

### Basic Setup

```bash
set -g @theme_plugins 'cpu'
```

### Custom Icon and Colors

```bash
# Alternative icons
set -g @theme_plugin_cpu_icon '󰻠'
set -g @theme_plugin_cpu_accent_color 'red'
```

### Conditional Display

```bash
# Show CPU only when above 50%
set -g @theme_plugin_cpu_display_threshold '50'
set -g @theme_plugin_cpu_display_condition 'gt'

# Show only when below 30% (idle monitoring)
set -g @theme_plugin_cpu_display_threshold '30'
set -g @theme_plugin_cpu_display_condition 'le'
```

### Custom Thresholds

```bash
# Adjust warning/critical thresholds
set -g @theme_plugin_cpu_warning_threshold '60'
set -g @theme_plugin_cpu_critical_threshold '85'

# Custom threshold colors
set -g @theme_plugin_cpu_warning_accent_color 'orange'
set -g @theme_plugin_cpu_critical_accent_color 'red'
```

### Update Frequency

```bash
# More frequent updates
set -g @theme_plugin_cpu_cache_ttl 1

# Less frequent (save resources)
set -g @theme_plugin_cpu_cache_ttl 5
```

## Output Format

Displays CPU usage as a percentage:

```
 15%    # Low usage
 47%    # Moderate usage
 89%    # High usage
```

## Platform Support

| Platform | Detection Method | Status |
|----------|-----------------|--------|
| macOS | `ps -A -o %cpu` | ✅ Full |
| Linux | `mpstat` or `/proc/stat` | ✅ Full |
| BSD | `ps -A -o %cpu` | ✅ Full |

### Linux Requirements

On Linux, the plugin uses `mpstat` from the `sysstat` package:

```bash
# Ubuntu/Debian
sudo apt install sysstat

# Fedora/RHEL
sudo dnf install sysstat

# Arch
sudo pacman -S sysstat
```

**Fallback**: If `mpstat` is not available, the plugin uses `/proc/stat` parsing.

## Color Coding

CPU usage can be color-coded based on thresholds (theme-dependent):

| Usage | Indication |
|-------|------------|
| < 50% | Normal (green) |
| 50-75% | Moderate (yellow) |
| > 75% | High (orange/red) |

## Complete Example

```bash
# Enable CPU monitoring
set -g @theme_plugins 'datetime,cpu,memory,loadavg'

# Custom CPU icon
set -g @theme_plugin_cpu_icon '󰻠 '

# Red accent color
set -g @theme_plugin_cpu_accent_color 'red'

# Update every second for real-time monitoring
set -g @theme_plugin_cpu_cache_ttl 1
```

## Interpretation

### Understanding CPU Percentage

- **Single-core**: 100% = one core fully utilized
- **Multi-core**: 400% on a 4-core system = all cores at 100%
- **Display**: The plugin typically shows **total CPU usage** across all cores

### Normal Ranges

| Usage | Description |
|-------|-------------|
| 0-20% | Idle/light usage |
| 20-50% | Normal usage |
| 50-80% | Heavy usage |
| 80-100% | System under load |

## Troubleshooting

### CPU showing 0%

1. **Check mpstat** (Linux):
   ```bash
   mpstat 1 1
   ```

2. **Verify ps command** (macOS/BSD):
   ```bash
   ps -A -o %cpu | awk '{s+=$1} END {print s}'
   ```

3. **Test plugin directly**:
   ```bash
   ~/.tmux/plugins/tmux-tokyo-night/src/plugin/cpu.sh
   ```

### Inaccurate readings

- **Short spikes**: Reduce `cache_ttl` to 1 second for more responsive updates
- **Averaging**: CPU usage is sampled, not averaged over time
- **System load**: Consider using [LoadAvg plugin](LoadAvg) for load average

### High CPU from monitoring

If the CPU plugin itself causes high usage:
- Increase `cache_ttl` to 5-10 seconds
- Ensure `mpstat` is installed (more efficient than fallback)
- Check for other intensive background processes

## Performance

- **Update frequency**: Configurable via `cache_ttl` (default: 2s)
- **Cache**: Cached to avoid constant system calls
- **CPU impact**: 
  - With `mpstat`: Very low (~0.1% CPU)
  - Without `mpstat`: Low (~0.5% CPU)

## Use Cases

### Development
Monitor CPU during compilation, testing, or running dev servers:
```bash
set -g @theme_plugins 'datetime,cpu,memory,git'
```

### System Administration
Track system load alongside other metrics:
```bash
set -g @theme_plugins 'cpu,memory,loadavg,disk,network'
```

### Performance Tuning
Real-time monitoring during optimization:
```bash
set -g @theme_plugin_cpu_cache_ttl 1  # 1-second updates
```

## Tips

1. **Combine with LoadAvg**: Use both CPU and LoadAvg for complete picture
2. **Real-time needs**: Set `cache_ttl` to 1 for responsive monitoring
3. **Resource saving**: Increase `cache_ttl` to 5-10 if you don't need real-time data
4. **Multi-core systems**: High percentages (>100%) indicate multiple cores in use
5. **Identify issues**: Sustained high CPU (>80%) may indicate runaway processes

## Related

- [Memory Plugin](Memory) - Monitor RAM usage
- [LoadAvg Plugin](LoadAvg) - System load average
- [Temperature Plugin](Temperature) - Monitor CPU temperature (Linux)
- [Performance & Caching](Performance-Caching) - Optimize update frequency
