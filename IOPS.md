# IOPS Plugin

Display disk I/O statistics (throughput or IOPS) in your tmux status bar.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `iostat` | Yes | Disk I/O statistics tool (usually pre-installed) |

Note: On Linux, uses `/proc/diskstats` (built-in). On macOS, uses `iostat` (built-in).

## Basic Usage

```bash
set -g @powerkit_plugins 'iops'
```

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_iops_icon` | `` | Plugin icon |
| `@powerkit_plugin_iops_device` | `` | Disk device (auto-detected if empty) |
| `@powerkit_plugin_iops_format` | `throughput` | Display format (throughput/iops) |
| `@powerkit_plugin_iops_show_rw` | `both` | Show read/write/both |
| `@powerkit_plugin_iops_separator` | ` | ` | Separator between R/W values |
| `@powerkit_plugin_iops_show_when_idle` | `true` | Show when no activity |
| `@powerkit_plugin_iops_warning_threshold` | `100` | Warning threshold (MB/s) |
| `@powerkit_plugin_iops_critical_threshold` | `200` | Critical threshold (MB/s) |
| `@powerkit_plugin_iops_cache_ttl` | `2` | Cache time in seconds |

## Configuration Examples

### Throughput Format (default)

```bash
set -g @powerkit_plugin_iops_format 'throughput'
# Output: R:15.2M/s | W:8.4M/s
```

### IOPS Format

```bash
set -g @powerkit_plugin_iops_format 'iops'
# Output: R:1.2k | W:856
```

### Show Only Writes

```bash
set -g @powerkit_plugin_iops_show_rw 'write'
# Output: W:8.4M/s
```

### Show Only Reads

```bash
set -g @powerkit_plugin_iops_show_rw 'read'
# Output: R:15.2M/s
```

### Hide When Idle

```bash
set -g @powerkit_plugin_iops_show_when_idle 'false'
# Plugin hides when there's no disk activity
```

### Specific Device

```bash
# Linux
set -g @powerkit_plugin_iops_device 'nvme0n1'
# or
set -g @powerkit_plugin_iops_device 'sda'

# macOS
set -g @powerkit_plugin_iops_device 'disk0'
```

### Custom Thresholds

```bash
# Lower thresholds for SSD monitoring
set -g @powerkit_plugin_iops_warning_threshold '50'
set -g @powerkit_plugin_iops_critical_threshold '100'
```

### Custom Separator

```bash
set -g @powerkit_plugin_iops_separator ' · '
# Output: R:15.2M/s · W:8.4M/s
```

## Display Formats

### Throughput Format
Shows data transfer rate in human-readable format:
- Bytes/s: `R:512B/s`
- Kilobytes/s: `R:45K/s`
- Megabytes/s: `R:15.2M/s`
- Gigabytes/s: `R:1.2G/s`

### IOPS Format
Shows I/O operations per second:
- Under 1,000: `R:856`
- 1,000+: `R:1.2k`

## Threshold Behavior

The plugin uses a 3-tier threshold system based on maximum throughput (read or write):

| State | Condition | Color |
|-------|-----------|-------|
| Normal | Below warning threshold | Default |
| Warning | Between warning and critical | Yellow |
| Critical | Above critical threshold | Red |

## Device Detection

When no device is specified, the plugin auto-detects:

### Linux
- Detects root filesystem device from `df /`
- Handles NVMe devices (e.g., `nvme0n1`)
- Handles SATA/SAS devices (e.g., `sda`)

### macOS
- Defaults to `disk0` (main system disk)
- Uses `iostat` for statistics

## Dependencies

| Platform | Dependencies |
|----------|--------------|
| Linux | `/proc/diskstats` (built-in) |
| macOS | `iostat` (built-in) |

## Platform Support

| Platform | Support | Method |
|----------|---------|--------|
| Linux | ✅ | `/proc/diskstats` |
| macOS | ✅ | `iostat` |
| WSL | ✅ | `/proc/diskstats` |

## Example Output

```
# Throughput format with both R/W
R:15.2M/s | W:8.4M/s

# IOPS format with both R/W
R:1.2k | W:856

# High activity (critical threshold)
R:250.0M/s | W:180.5M/s  (displayed in red)

# Idle (when show_when_idle=true)
R:0B/s | W:0B/s
```

## Technical Notes

- Statistics are calculated as delta between measurements
- First measurement shows 0 (no previous data)
- Interval is dynamically calculated based on time between reads
- Cache TTL of 2 seconds provides near real-time updates

## All Options

| Option | Default | Description |
|--------|---------|-------------|
| `icon` | `` | Plugin icon |
| `device` | `` | Disk device (auto-detect) |
| `format` | `throughput` | Display format |
| `show_rw` | `both` | Show read/write/both |
| `separator` | ` | ` | R/W separator |
| `show_when_idle` | `true` | Show when idle |
| `warning_threshold` | `100` | Warning MB/s |
| `critical_threshold` | `200` | Critical MB/s |
| `cache_ttl` | `2` | Cache seconds |
