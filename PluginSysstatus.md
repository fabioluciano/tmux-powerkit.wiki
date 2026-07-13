# Plugin: sysstatus

Display an aggregated system health badge combining CPU, memory, disk, and temperature status.

## Screenshot

```
 OK     # badge format - green (all healthy)
 WARN   # badge format - yellow (at least one warning)
 CRIT   # badge format - red (at least one critical)

 2 WARN # count format - two metrics at warning level
 1 CRIT # count format - one metric at critical level

 CPU WARN|DISK WARN  # detail format - shows which metrics are unhealthy
 MEM CRIT           # detail format - single critical metric
```

## Requirements

| Property | Value |
|----------|-------|
| **Platform** | macOS, Linux |
| **Dependencies** | `top`/`free`/`df` (built-in), optional: `osx-cpu-temp`/`smctemp` (macOS) or `/sys/class/thermal` (Linux) |
| **Content Type** | dynamic |
| **Presence** | always |

## Quick Start

```bash
set -g @powerkit_plugins "sysstatus"
```

## Configuration Example

```bash
# Enable plugin
set -g @powerkit_plugins "sysstatus"

# Icon
set -g @powerkit_plugin_sysstatus_icon ""

# CPU thresholds
set -g @powerkit_plugin_sysstatus_cpu_warning "70"
set -g @powerkit_plugin_sysstatus_cpu_critical "90"

# Memory thresholds
set -g @powerkit_plugin_sysstatus_mem_warning "80"
set -g @powerkit_plugin_sysstatus_mem_critical "95"

# Disk thresholds
set -g @powerkit_plugin_sysstatus_disk_warning "80"
set -g @powerkit_plugin_sysstatus_disk_critical "95"

# Temperature thresholds (optional)
set -g @powerkit_plugin_sysstatus_temp_warning "75"
set -g @powerkit_plugin_sysstatus_temp_critical "90"

# Display format: badge, count, or detail
set -g @powerkit_plugin_sysstatus_format "badge"

# Cache duration (seconds)
set -g @powerkit_plugin_sysstatus_cache_ttl "10"
```

## Options Reference

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_plugin_sysstatus_icon` | icon | `` | Plugin icon |
| `@powerkit_plugin_sysstatus_cpu_warning` | number | `70` | CPU warning threshold (%) |
| `@powerkit_plugin_sysstatus_cpu_critical` | number | `90` | CPU critical threshold (%) |
| `@powerkit_plugin_sysstatus_mem_warning` | number | `80` | Memory warning threshold (%) |
| `@powerkit_plugin_sysstatus_mem_critical` | number | `95` | Memory critical threshold (%) |
| `@powerkit_plugin_sysstatus_disk_warning` | number | `80` | Disk warning threshold (%) |
| `@powerkit_plugin_sysstatus_disk_critical` | number | `95` | Disk critical threshold (%) |
| `@powerkit_plugin_sysstatus_temp_warning` | number | `75` | Temperature warning threshold (°C) |
| `@powerkit_plugin_sysstatus_temp_critical` | number | `90` | Temperature critical threshold (°C) |
| `@powerkit_plugin_sysstatus_format` | string | `badge` | Display format: `badge`, `count`, `detail` |
| `@powerkit_plugin_sysstatus_cache_ttl` | number | `10` | Cache duration in seconds |
| `@powerkit_plugin_sysstatus_show_only_on_threshold` | bool | `false` | Hide the badge while health is `ok` |

## States

| State | Condition | Visibility |
|-------|-----------|------------|
| `active` | Plugin loaded | Always visible |

## Health Levels

| Level | Condition | Color |
|-------|-----------|-------|
| `ok` | All metrics below warning thresholds | Green |
| `warning` | At least one metric at warning level (but none critical) | Yellow |
| `error` | At least one metric at critical level | Red |

Health is determined by worst-case aggregation using `health_max()` across all four metrics (CPU, memory, disk, temperature).

## Display Formats

### Badge Format (`badge`)

Shows a single status indicator representing overall system health:

- `OK` - All metrics healthy (green)
- `WARN` - At least one warning-level metric (yellow)
- `CRIT` - At least one critical-level metric (red)

### Count Format (`count`)

Shows the count of unhealthy metrics:

- `OK` - All healthy (green)
- `1 WARN` - One warning metric (yellow)
- `2 WARN 1 CRIT` - Multiple issues (red if any critical)

### Detail Format (`detail`)

Shows which specific metrics are unhealthy:

- `OK` - All healthy (green)
- `CPU WARN|DISK WARN` - Two metrics at warning (yellow)
- `MEM CRIT` - Memory at critical (red)

## How It Works

When CPU, memory, disk, or temperature data has already been collected in the current lifecycle, sysstatus reuses its raw metric and applies sysstatus thresholds. It falls back to self-contained collection when the source plugin is not active or has no data.

### Platform-Specific Backends

| Metric | macOS | Linux |
|--------|-------|-------|
| **CPU** | `top -l 1` | `top -bn1` |
| **Memory** | `memory_pressure` | `/proc/meminfo` |
| **Disk** | `df /` | `df /` |
| **Temperature** | `osx-cpu-temp` or `smctemp` | `/sys/class/thermal/thermal_zone0/temp` |

**Note:** Temperature monitoring is optional. The plugin works correctly on systems without temperature sensors—temperature is simply excluded from health aggregation if unavailable.

## Examples

### Minimal Configuration

```bash
set -g @powerkit_plugins "sysstatus"
```

### Raised Thresholds for Workstations

```bash
set -g @powerkit_plugins "sysstatus"
set -g @powerkit_plugin_sysstatus_cpu_warning "85"
set -g @powerkit_plugin_sysstatus_cpu_critical "95"
set -g @powerkit_plugin_sysstatus_mem_warning "90"
set -g @powerkit_plugin_sysstatus_mem_critical "98"
```

### Detail Format for Diagnostics

```bash
set -g @powerkit_plugins "sysstatus"
set -g @powerkit_plugin_sysstatus_format "detail"
```

## Troubleshooting

### Always Shows OK

- If temperature sensors are unavailable, the plugin still functions correctly
- Check that thresholds aren't set too high for your workload
- Verify `top`, `free`/`memory_pressure`, and `df` commands work in your terminal

### Temperature Not Shown

- macOS: Install `osx-cpu-temp` via Homebrew (`brew install osx-cpu-temp`) or use `smctemp`
- Linux: Check if `/sys/class/thermal/thermal_zone0/temp` exists
- Temperature is optional—plugin works without it

### High False Positives (False Warnings)

- Raise warning thresholds to match your normal workload
- Increase `cache_ttl` to smooth out brief spikes
- Use `detail` format to identify which metric triggers warnings

## Related Plugins

- [PluginCpu](PluginCpu) - Dedicated CPU usage monitoring
- [PluginMemory](PluginMemory) - Memory usage monitoring
- [PluginDisk](PluginDisk) - Disk usage monitoring
- [PluginTemperature](PluginTemperature) - CPU temperature monitoring
