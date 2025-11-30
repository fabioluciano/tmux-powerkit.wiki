# Memory Plugin

Monitor RAM usage in your status bar.

## Overview

The memory plugin displays current memory usage with human-readable formatting (GB/MB). Shows both used and total memory for quick capacity assessment.

## Configuration

### Basic Setup

```bash
set -g @theme_plugins 'memory'
```

### Icon

Customize the memory icon:

```bash
# Default
set -g @theme_plugin_memory_icon ' '

# Alternative icons
set -g @theme_plugin_memory_icon ' '
set -g @theme_plugin_memory_icon '󰍛 '
set -g @theme_plugin_memory_icon '🧠 '
```

### Accent Color

Change the accent color:

```bash
# Default: cyan
set -g @theme_plugin_memory_accent_color 'cyan'

# Other colors: red, green, yellow, blue, magenta, white
set -g @theme_plugin_memory_accent_color 'yellow'
```

### Cache TTL

Adjust update frequency:

```bash
# Default: 2 seconds
set -g @theme_plugin_memory_cache_ttl 2

# More frequent updates
set -g @theme_plugin_memory_cache_ttl 1

# Less frequent (save resources)
set -g @theme_plugin_memory_cache_ttl 5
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
