# Disk Plugin

Monitor disk space usage in your status bar.

## Overview

The Disk plugin displays disk space usage for a specified mount point. Useful for monitoring storage capacity and preventing disk full errors.

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_disk_icon` | `` | Default icon |
| `@powerkit_plugin_disk_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_disk_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_disk_mount` | `/` | Mount point to monitor |
| `@powerkit_plugin_disk_format` | `percent` | Display format: `percent`, `usage`, `free` |
| `@powerkit_plugin_disk_cache_ttl` | `60` | Cache time in seconds |
| `@powerkit_plugin_disk_warning_threshold` | `70` | Warning level (%) |
| `@powerkit_plugin_disk_critical_threshold` | `90` | Critical level (%) |
| `@powerkit_plugin_disk_warning_accent_color` | `warning` | Color for warning level |
| `@powerkit_plugin_disk_warning_accent_color_icon` | `warning` | Icon color for warning |
| `@powerkit_plugin_disk_critical_accent_color` | `error` | Color for critical level |
| `@powerkit_plugin_disk_critical_accent_color_icon` | `error` | Icon color for critical |
| `@powerkit_plugin_disk_display_condition` | `always` | Condição para exibir o plugin (`always`, `gt`, `lt`, `le`, `ge`, `eq`, `ne`) |
| `@powerkit_plugin_disk_display_threshold` |  | Valor de referência para a condição de exibição |

## Configuration Examples

### Basic Setup

```bash
set -g @powerkit_plugins 'disk'
```

### Monitor Specific Mount Point

```bash
# Monitor home directory
set -g @powerkit_plugin_disk_mount '/home'

# Monitor custom mount
set -g @powerkit_plugin_disk_mount '/mnt/data'
```

### Display Format

```bash
# Show percentage (default)
set -g @powerkit_plugin_disk_format 'percent'

# Show usage: "45G/512G"
set -g @powerkit_plugin_disk_format 'usage'

# Show free space: "467G free"
set -g @powerkit_plugin_disk_format 'free'
```

### Conditional Display

```bash
# Show disk only when above 70% usage
set -g @powerkit_plugin_disk_display_threshold '70'
set -g @powerkit_plugin_disk_display_condition 'gt'

# Show only when below 30% free
set -g @powerkit_plugin_disk_display_threshold '30'
set -g @powerkit_plugin_disk_display_condition 'le'
```

### Custom Thresholds

```bash
# Adjust warning/critical thresholds
set -g @powerkit_plugin_disk_warning_threshold '75'
set -g @powerkit_plugin_disk_critical_threshold '90'

# Custom threshold colors
set -g @powerkit_plugin_disk_warning_accent_color 'warning'
set -g @powerkit_plugin_disk_critical_accent_color 'error'
```

### Exemplo: Exibir apenas quando uso acima de 80%

```bash
# Só mostra o plugin quando o uso do disco está acima de 80%
set -g @powerkit_plugin_disk_display_condition 'gt'
set -g @powerkit_plugin_disk_display_threshold '80'
```

### Custom Icon and Colors

```bash
# Alternative icons
set -g @powerkit_plugin_disk_icon '💾'
set -g @powerkit_plugin_disk_accent_color 'info'
```

### Update Frequency

```bash
# More frequent updates
set -g @powerkit_plugin_disk_cache_ttl 30

# Less frequent (save resources)
set -g @powerkit_plugin_disk_cache_ttl 120
```

## Output Format

### Percentage Mode (Default)

```
󰋊 65%       # 65% disk usage
󰋊 15%       # 15% disk usage
󰋊 92%       # 92% disk usage (critical)
```

### Usage Mode

```
󰋊 45G/512G  # 45GB used of 512GB total
󰋊 1.2T/2T   # 1.2TB used of 2TB total
```

### Free Mode

```
󰋊 467G free # 467GB free space
󰋊 800G free # 800GB free space
```

## Dynamic Behavior

### Warning State

When disk usage exceeds `@powerkit_plugin_disk_warning_threshold` (default: 70%):
- Accent color changes to `@powerkit_plugin_disk_warning_accent_color`
- Visual warning to monitor disk space

### Critical State

When disk usage exceeds `@powerkit_plugin_disk_critical_threshold` (default: 90%):
- Accent color changes to `@powerkit_plugin_disk_critical_accent_color`
- Urgent warning to free disk space

## Platform Support

| Platform | Detection Method | Status |
|----------|-----------------|--------|
| macOS | `df -H` | ✅ Full |
| Linux | `df -h` | ✅ Full |
| BSD | `df -h` | ✅ Full |
| WSL | `df -h` | ✅ Full |

## Complete Example

```bash
# Enable disk monitoring
set -g @powerkit_plugins 'cpu,memory,disk'

# Monitor /home partition
set -g @powerkit_plugin_disk_mount '/home'

# Show usage format
set -g @powerkit_plugin_disk_format 'usage'

# Show only when above 60% usage
set -g @powerkit_plugin_disk_display_condition 'gt'
set -g @powerkit_plugin_disk_display_threshold '60'

# Custom thresholds
set -g @powerkit_plugin_disk_warning_threshold '75'
set -g @powerkit_plugin_disk_critical_threshold '85'

# Custom icon
set -g @powerkit_plugin_disk_icon '󰋊'
set -g @powerkit_plugin_disk_accent_color 'info'

# Update every 2 minutes
set -g @powerkit_plugin_disk_cache_ttl 120
```

## Troubleshooting

### Disk not showing

1. **Test directly**:
   ```bash
   ~/.tmux/plugins/tmux-powerkit/src/plugin/disk.sh
   ```

2. **Verify mount point**:
   ```bash
   df -h
   ```

3. **Check threshold settings**:
   - If using `display_condition`, verify the condition is met

### Incorrect values

- Ensure the mount point exists
- Check `df` command output
- Try reducing `cache_ttl` for more frequent updates

## Tips

1. **Monitor important partitions**: Use separate plugins for `/`, `/home`, `/var`
2. **Set appropriate thresholds**: Leave enough buffer before disk fills
3. **Conditional display**: Hide when disk usage is normal, show when getting full
4. **Update frequency**: 60-120 seconds is usually sufficient for disk monitoring

## Related

- [CPU Plugin](CPU) - Monitor processor usage
- [Memory Plugin](Memory) - Monitor RAM usage
- [Performance & Caching](Performance-Caching) - Optimize cache settings
