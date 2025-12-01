# Disk Plugin

Monitor disk space usage in your status bar.

## Overview

The Disk plugin displays disk space usage for a specified mount point. Useful for monitoring storage capacity and preventing disk full errors.

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@theme_plugin_disk_icon` | `󰋊` | Default icon |
| `@theme_plugin_disk_accent_color` | `blue7` | Default accent color |
| `@theme_plugin_disk_accent_color_icon` | `blue0` | Default icon accent color |
| `@theme_plugin_disk_mount` | `/` | Mount point to monitor |
| `@theme_plugin_disk_format` | `percent` | Display format: `percent`, `usage`, `free` |
| `@theme_plugin_disk_cache_ttl` | `60` | Cache time in seconds |
| `@theme_plugin_disk_display_condition` | `always` | Condition: `le`, `lt`, `ge`, `gt`, `eq`, `ne`, `always` |
| `@theme_plugin_disk_display_threshold` | - | Show only when condition is met |
| `@theme_plugin_disk_warning_threshold` | `70` | Warning level (%) |
| `@theme_plugin_disk_critical_threshold` | `90` | Critical level (%) |
| `@theme_plugin_disk_warning_accent_color` | `yellow` | Color for warning level |
| `@theme_plugin_disk_warning_accent_color_icon` | `orange` | Icon color for warning |
| `@theme_plugin_disk_critical_accent_color` | `red` | Color for critical level |
| `@theme_plugin_disk_critical_accent_color_icon` | `red1` | Icon color for critical |

## Configuration Examples

### Basic Setup

```bash
set -g @theme_plugins 'disk'
```

### Monitor Specific Mount Point

```bash
# Monitor home directory
set -g @theme_plugin_disk_mount '/home'

# Monitor custom mount
set -g @theme_plugin_disk_mount '/mnt/data'
```

### Display Format

```bash
# Show percentage (default)
set -g @theme_plugin_disk_format 'percent'

# Show usage: "45G/512G"
set -g @theme_plugin_disk_format 'usage'

# Show free space: "467G free"
set -g @theme_plugin_disk_format 'free'
```

### Conditional Display

```bash
# Show disk only when above 70% usage
set -g @theme_plugin_disk_display_threshold '70'
set -g @theme_plugin_disk_display_condition 'gt'

# Show only when below 30% free
set -g @theme_plugin_disk_display_threshold '30'
set -g @theme_plugin_disk_display_condition 'le'
```

### Custom Thresholds

```bash
# Adjust warning/critical thresholds
set -g @theme_plugin_disk_warning_threshold '75'
set -g @theme_plugin_disk_critical_threshold '90'

# Custom threshold colors
set -g @theme_plugin_disk_warning_accent_color 'yellow'
set -g @theme_plugin_disk_critical_accent_color 'red'
```

### Custom Icon and Colors

```bash
# Alternative icons
set -g @theme_plugin_disk_icon '💾'
set -g @theme_plugin_disk_accent_color 'cyan'
```

### Update Frequency

```bash
# More frequent updates
set -g @theme_plugin_disk_cache_ttl 30

# Less frequent (save resources)
set -g @theme_plugin_disk_cache_ttl 120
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

When disk usage exceeds `@theme_plugin_disk_warning_threshold` (default: 70%):
- Accent color changes to `@theme_plugin_disk_warning_accent_color`
- Visual warning to monitor disk space

### Critical State

When disk usage exceeds `@theme_plugin_disk_critical_threshold` (default: 90%):
- Accent color changes to `@theme_plugin_disk_critical_accent_color`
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
set -g @theme_plugins 'cpu,memory,disk'

# Monitor /home partition
set -g @theme_plugin_disk_mount '/home'

# Show usage format
set -g @theme_plugin_disk_format 'usage'

# Show only when above 60% usage
set -g @theme_plugin_disk_display_condition 'gt'
set -g @theme_plugin_disk_display_threshold '60'

# Custom thresholds
set -g @theme_plugin_disk_warning_threshold '75'
set -g @theme_plugin_disk_critical_threshold '85'

# Custom icon
set -g @theme_plugin_disk_icon '󰋊'
set -g @theme_plugin_disk_accent_color 'cyan'

# Update every 2 minutes
set -g @theme_plugin_disk_cache_ttl 120
```

## Troubleshooting

### Disk not showing

1. **Test directly**:
   ```bash
   ~/.tmux/plugins/tmux-tokyo-night/src/plugin/disk.sh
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
