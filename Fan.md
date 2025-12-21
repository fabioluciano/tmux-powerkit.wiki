# Fan Plugin

Display system fan speed (RPM).

## Overview

The Fan plugin shows the current fan speed in RPM, useful for monitoring cooling system activity.

> **⚠️ Note:** MacBook Air models (M1/M2/M3/M4) are **fanless** and this plugin will not display anything on these devices.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `sensors` (Linux) | Yes | lm-sensors for reading fan speed data |
| Platform-specific tools | Yes | Varies by system (hwmon, dell_smm, ThinkPad ACPI, etc.) |

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_fan_icon` | `` | Normal fan icon |
| `@powerkit_plugin_fan_icon_fast` | `` | Icon when fan is spinning fast |
| `@powerkit_plugin_fan_source` | `auto` | Fan source: `auto`, `dell`, `thinkpad`, `hwmon` |
| `@powerkit_plugin_fan_format` | `raw` | Output format: `raw`, `krpm`, `full` |
| `@powerkit_plugin_fan_selection` | `auto` | Fan selection: `auto` or `all` |
| `@powerkit_plugin_fan_separator` | ` \| ` | Separator when showing multiple fans |
| `@powerkit_plugin_fan_cache_ttl` | `10` | Cache duration in seconds |
| `@powerkit_plugin_fan_hide_when_idle` | `false` | Hide when fan is at 0 RPM |
| `@powerkit_plugin_fan_warning_threshold` | `3000` | RPM to trigger warning color |
| `@powerkit_plugin_fan_critical_threshold` | `5000` | RPM to trigger critical color |

## Display Formats

| Format | Description | Example |
|--------|-------------|---------|
| `raw` | RPM as number | `2500` |
| `krpm` | Thousands with suffix | `2.5k` |
| `full` | Full with unit | `2500 RPM` |

## Fan Selection Modes

| Mode | Description | Example Output |
|------|-------------|----------------|
| `auto` | Show first non-zero fan (default) | `2070` |
| `all` | Show all fans with separator | `2070 \| 1925 \| 4440` |

## Usage Examples

### Default (First Fan)

Display the first non-zero fan speed:

```bash
set -g @powerkit_plugin_fan_selection "auto"
```

**Result**: `2070`

### Show All Fans

Display all fans separated by " | ":

```bash
set -g @powerkit_plugin_fan_selection "all"
set -g @powerkit_plugin_fan_separator " | "
```

**Result**: `2070 | 1925 | 0 | 0 | 4440 | 0`

### Hide Idle Fans

Display only fans with RPM > 0:

```bash
set -g @powerkit_plugin_fan_selection "all"
set -g @powerkit_plugin_fan_hide_when_idle "true"
set -g @powerkit_plugin_fan_separator " | "
```

**Result**: `2070 | 1925 | 4440`

### Compact Display

Show all active fans in thousands format with minimal separator:

```bash
set -g @powerkit_plugin_fan_selection "all"
set -g @powerkit_plugin_fan_hide_when_idle "true"
set -g @powerkit_plugin_fan_format "krpm"
set -g @powerkit_plugin_fan_separator " "
```

**Result**: `2.1k 1.9k 4.4k`

## Platform Support

### Linux

**Supported systems:**
- Dell laptops: Uses `dell_smm` hwmon driver
- ThinkPads: Uses `/proc/acpi/ibm/fan`
- ASUS motherboards: Requires `nct6775` module (Nuvoton Super I/O chips)
- Generic: Uses hwmon subsystem

**ASUS motherboard setup (X670E, B550, etc.):**

If fan sensors are not detected, you may need to load the NCT6775 module:

```bash
# Load module (temporary)
sudo modprobe nct6775 force_id=0xd42a

# Make permanent
echo "nct6775" | sudo tee /etc/modules-load.d/nct6775.conf
echo "options nct6775 force_id=0xd42a" | sudo tee /etc/modprobe.d/nct6775.conf

# Verify sensors are available
sensors
```

### macOS

**Requirements:**
- `smctemp`, `istats`, or `osx-cpu-temp`
- **Note:** MacBook Air models (M1/M2/M3/M4) are fanless

**Installation:**
```bash
# Via Homebrew
brew install osx-cpu-temp

# Via Ruby gem (istats)
gem install iStats
```
