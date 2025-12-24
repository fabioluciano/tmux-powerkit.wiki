# Plugin: iops

Display disk I/O operations per second with real-time read/write statistics.

## Screenshot

```
 R:45 W:23    # Normal - green/ok
 R:650 W:450  # Warning - yellow
 R:1200 W:800 # Critical - red
```

## Requirements

| Property | Value |
|----------|-------|
| **Platform** | macOS, Linux |
| **Dependencies** | `iostat` |
| **Content Type** | dynamic |
| **Presence** | always |

## Installation

```bash
# macOS - iostat is built-in

# Linux (Debian/Ubuntu) - usually pre-installed
sudo apt install sysstat

# Linux (Fedora)
sudo dnf install sysstat

# Linux (Arch)
sudo pacman -S sysstat
```

## Quick Start

```bash
# Enable plugin
set -g @powerkit_plugins "iops"
```

## Configuration Example

```bash
# Enable plugin
set -g @powerkit_plugins "iops"

# Device to monitor
set -g @powerkit_plugin_iops_device "disk0"

# Display options
set -g @powerkit_plugin_iops_show_read "true"
set -g @powerkit_plugin_iops_show_write "true"

# Thresholds (total IOPS)
set -g @powerkit_plugin_iops_warning_threshold "500"
set -g @powerkit_plugin_iops_critical_threshold "1000"

# Icon
set -g @powerkit_plugin_iops_icon "󰓅"

# Cache duration (seconds) - iostat takes ~1 second
set -g @powerkit_plugin_iops_cache_ttl "10"
```

## Options Reference

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_plugin_iops_device` | string | `disk0` | Disk device to monitor (e.g., disk0, sda, nvme0n1) |
| `@powerkit_plugin_iops_show_read` | bool | `true` | Show read IOPS |
| `@powerkit_plugin_iops_show_write` | bool | `true` | Show write IOPS |
| `@powerkit_plugin_iops_warning_threshold` | number | `500` | Warning threshold (total IOPS) |
| `@powerkit_plugin_iops_critical_threshold` | number | `1000` | Critical threshold (total IOPS) |
| `@powerkit_plugin_iops_icon` | icon | `󰓅` | Disk icon |
| `@powerkit_plugin_iops_cache_ttl` | number | `10` | Cache duration in seconds |
| `@powerkit_plugin_iops_show_only_on_threshold` | bool | `false` | Only show when above warning threshold |

## States

| State | Condition | Visibility |
|-------|-----------|------------|
| `active` | iostat available and collecting data | Visible |

## Health Levels

| Level | Condition | Color |
|-------|-----------|-------|
| `ok` | Total IOPS below warning threshold | Green |
| `warning` | Total IOPS between warning and critical | Yellow |
| `error` | Total IOPS above critical threshold | Red |

## Context Values

| Context | Description |
|---------|-------------|
| `idle` | No I/O activity (0 IOPS) |
| `read_heavy` | Read IOPS > 2× write IOPS |
| `write_heavy` | Write IOPS > 2× read IOPS |
| `balanced` | Similar read and write activity |

## Platform Differences

| Platform | Method | Notes |
|----------|--------|-------|
| macOS | `iostat -c 2 -w 1` | Transactions per second |
| Linux | `iostat -x 1 2` | Read/write operations per second |

## Examples

### Minimal Configuration

```bash
set -g @powerkit_plugins "iops"
```

### Monitor Specific Device

```bash
set -g @powerkit_plugins "iops"
set -g @powerkit_plugin_iops_device "nvme0n1"  # Linux NVMe
# set -g @powerkit_plugin_iops_device "sda"    # Linux SATA
# set -g @powerkit_plugin_iops_device "disk1"  # macOS
```

### Show Only Write IOPS

```bash
set -g @powerkit_plugins "iops"
set -g @powerkit_plugin_iops_show_read "false"
set -g @powerkit_plugin_iops_show_write "true"
```

### Custom Thresholds for High-Performance Systems

```bash
set -g @powerkit_plugins "iops"
set -g @powerkit_plugin_iops_warning_threshold "2000"
set -g @powerkit_plugin_iops_critical_threshold "5000"
```

### Show Only When Busy

```bash
set -g @powerkit_plugins "iops"
set -g @powerkit_plugin_iops_show_only_on_threshold "true"
set -g @powerkit_plugin_iops_warning_threshold "100"
```

## Troubleshooting

### No Data Showing

1. Check if iostat is installed:
   ```bash
   which iostat
   ```

2. Verify device name is correct:
   ```bash
   # macOS
   iostat -d

   # Linux
   iostat -x
   lsblk
   ```

3. Check permissions (Linux):
   ```bash
   # sysstat may need to be enabled
   sudo systemctl enable sysstat
   sudo systemctl start sysstat
   ```

### Wrong Device Name

- **macOS**: Use `disk0`, `disk1`, etc. (check with `diskutil list`)
- **Linux**: Use `sda`, `nvme0n1`, etc. (check with `lsblk` or `iostat -x`)

### High CPU Usage from iostat

- Increase cache TTL to reduce iostat calls:
  ```bash
  set -g @powerkit_plugin_iops_cache_ttl "30"
  ```

## Performance Notes

- iostat takes ~1 second to collect data (waits for statistics)
- Default cache TTL is 10 seconds to balance accuracy and performance
- Consider higher cache TTL on battery-powered devices

## Related Plugins

- [PluginDisk](PluginDisk) - Disk space usage
- [PluginCpu](PluginCpu) - CPU usage monitoring
- [PluginNetwork](PluginNetwork) - Network traffic monitoring
