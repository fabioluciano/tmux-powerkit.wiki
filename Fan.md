# Fan Plugin

Display system fan speed (RPM).

## Overview

The Fan plugin shows the current fan speed in RPM, useful for monitoring cooling system activity.

> **⚠️ Note:** MacBook Air models (M1/M2/M3/M4) are **fanless** and this plugin will not display anything on these devices.

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_fan_icon` | `` | Normal fan icon |
| `@powerkit_plugin_fan_icon_fast` | `` | Icon when fan is spinning fast |
| `@powerkit_plugin_fan_source` | `auto` | Fan source: `auto`, `dell`, `thinkpad`, `hwmon` |
| `@powerkit_plugin_fan_format` | `raw` | Output format: `raw`, `krpm`, `full` |
| `@powerkit_plugin_fan_cache_ttl` | `5` | Cache duration in seconds |
| `@powerkit_plugin_fan_hide_when_idle` | `false` | Hide when fan is at 0 RPM |
| `@powerkit_plugin_fan_warning_threshold` | `3000` | RPM to trigger warning color |
| `@powerkit_plugin_fan_critical_threshold` | `5000` | RPM to trigger critical color |

## Display Formats

| Format | Description | Example |
|--------|-------------|---------|
| `raw` | RPM as number | `2500` |
| `krpm` | Thousands with suffix | `2.5k` |
| `full` | Full with unit | `2500 RPM` |

## Platform Support

### Linux
- Dell laptops: Uses `dell_smm` hwmon driver
- ThinkPads: Uses `/proc/acpi/ibm/fan`
- Generic: Uses hwmon subsystem

### macOS
- Requires: `smctemp`, `istats`, or `osx-cpu-temp`
