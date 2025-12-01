# Memory Plugin

Monitor RAM usage in your status bar.

## Overview

The memory plugin displays current memory usage with human-readable formatting (GB/MB). Shows both used and total memory for quick capacity assessment.

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@theme_plugin_memory_icon` | `` | Default icon |
| `@theme_plugin_memory_accent_color` | `blue7` | Default accent color |
| `@theme_plugin_memory_accent_color_icon` | `blue0` | Default icon accent color |
| `@theme_plugin_memory_format` | `percent` | Display format: `percent` or `usage` (e.g., `4.2G/16G`) |
| `@theme_plugin_memory_cache_ttl` | `5` | Cache time in seconds |
| `@theme_plugin_memory_display_condition` | `always` | Condition: `le`, `lt`, `ge`, `gt`, `eq`, `ne`, `always` |
| `@theme_plugin_memory_display_threshold` | - | Show only when condition is met |
| `@theme_plugin_memory_warning_threshold` | `70` | Warning level (%) |
| `@theme_plugin_memory_critical_threshold` | `90` | Critical level (%) |
| `@theme_plugin_memory_warning_accent_color` | `yellow` | Color for warning level |
| `@theme_plugin_memory_warning_accent_color_icon` | `orange` | Icon color for warning |
| `@theme_plugin_memory_critical_accent_color` | `red` | Color for critical level |
| `@theme_plugin_memory_critical_accent_color_icon` | `red1` | Icon color for critical |

## Configuration Examples

### Basic Setup

```bash
set -g @theme_plugins 'memory'
```

### Display Format

```bash
# Show as percentage (default)
set -g @theme_plugin_memory_format 'percent'

# Show as usage (e.g., 7.2G/16.0G)
set -g @theme_plugin_memory_format 'usage'
```

### Conditional Display

```bash
# Show memory only when above 70%
set -g @theme_plugin_memory_display_threshold '70'
set -g @theme_plugin_memory_display_condition 'gt'

# Show only when below 50% (low memory monitoring)
set -g @theme_plugin_memory_display_threshold '50'
set -g @theme_plugin_memory_display_condition 'le'
```

### Custom Thresholds

```bash
# Adjust warning/critical thresholds
set -g @theme_plugin_memory_warning_threshold '75'
set -g @theme_plugin_memory_critical_threshold '90'

# Custom threshold colors
set -g @theme_plugin_memory_warning_accent_color 'yellow'
set -g @theme_plugin_memory_critical_accent_color 'red'
```

### Custom Icon and Colors

```bash
# Alternative icons
set -g @theme_plugin_memory_icon '󰍛'
set -g @theme_plugin_memory_accent_color 'yellow'
```

### Update Frequency

```bash
# More frequent updates
set -g @theme_plugin_memory_cache_ttl 2

# Less frequent (save resources)
set -g @theme_plugin_memory_cache_ttl 10
```

## Output Format

Displays memory usage as `used/total`:

```
 7.2G/16.0G    # 7.2GB used out of 16GB total
 512M/2.0G     # 512MB used out of 2GB total
 15.8G/16.0G   # Nearly full memory
```

**Format**: The plugin automatically chooses appropriate units (GB/MB) for readability.

## Platform Support

| Platform | Detection Method | Status |
|----------|-----------------|--------|
| macOS | `vm_stat` | ✅ Full |
| Linux | `/proc/meminfo` | ✅ Full |
| BSD | `sysctl hw.physmem` | ✅ Full |

## Calculation Details

### Linux
Reads from `/proc/meminfo`:
- **Total**: `MemTotal`
- **Used**: `MemTotal - MemAvailable`

### macOS
Uses `vm_stat` command:
- **Total**: `sysctl hw.memsize`
- **Used**: Calculates from active + wired + compressed memory

### BSD
Uses `sysctl`:
- **Total**: `hw.physmem`
- **Used**: Calculates from kernel statistics

## Complete Example

```bash
# Enable memory monitoring
set -g @theme_plugins 'datetime,cpu,memory,disk'

# Custom memory icon
set -g @theme_plugin_memory_icon '󰍛 '

# Yellow accent color
set -g @theme_plugin_memory_accent_color 'yellow'

# Update every 3 seconds
set -g @theme_plugin_memory_cache_ttl 3
```

## Interpretation

### Memory Usage Levels

| Usage | Description | Action |
|-------|-------------|--------|
| < 50% | Plenty of free RAM | Normal operation |
| 50-75% | Moderate usage | Monitor applications |
| 75-90% | High usage | Consider closing apps |
| > 90% | Critical | Risk of swapping/slowdown |

### Common Patterns

```
 2.1G/8.0G     # Light usage (26%)
 6.4G/16.0G    # Moderate usage (40%)
 14.2G/16.0G   # Heavy usage (89%)
 1.8G/2.0G     # Critical (90%)
```

## Troubleshooting

### Memory showing 0

1. **Test directly**:
   ```bash
   ~/.tmux/plugins/tmux-tokyo-night/src/plugin/memory.sh
   ```

2. **Verify system command** (Linux):
   ```bash
   cat /proc/meminfo
   ```

3. **Verify system command** (macOS):
   ```bash
   vm_stat
   sysctl hw.memsize
   ```

### Incorrect values

- **Linux**: Ensure `/proc/meminfo` is readable
- **macOS**: Check `vm_stat` command output
- **All**: Try clearing cache with a tmux reload

### Format issues

Fixed in recent versions - if you see `7.2G7415M/16.0G16384M`, update to the latest version.

## Performance

- **Update frequency**: Configurable via `cache_ttl` (default: 2s)
- **Cache**: Cached to avoid constant system calls
- **CPU impact**: Very low (simple file read or system call)
- **Accuracy**: Reflects current memory state at update interval

## Use Cases

### Development
Monitor memory during builds or running multiple services:
```bash
set -g @theme_plugins 'cpu,memory,docker'
```

### System Administration
Track resource usage for capacity planning:
```bash
set -g @theme_plugins 'memory,disk,network,loadavg'
```

### Memory-Intensive Work
Real-time monitoring for data processing or VMs:
```bash
set -g @theme_plugin_memory_cache_ttl 1  # 1-second updates
set -g @theme_plugins 'memory,cpu,disk'
```

## Tips

1. **Memory vs Swap**: This shows RAM only, not swap usage
2. **Buffers/Cache**: On Linux, includes buffers/cache in "used" calculation
3. **Watch trends**: Monitor over time to identify memory leaks
4. **Combine with CPU**: High CPU + high memory often indicates resource issues
5. **Update frequency**: 2-5 seconds is usually sufficient for memory monitoring

## Related

- [CPU Plugin](CPU) - Monitor processor usage
- [Disk Plugin](Disk) - Monitor storage capacity
- [LoadAvg Plugin](LoadAvg) - System load average
- [Performance & Caching](Performance-Caching) - Optimize cache settings
