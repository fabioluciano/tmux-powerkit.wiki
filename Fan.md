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
| `@powerkit_plugin_fan_selection` | `auto` | Fan selection: `auto`, `all`, or specific fans like `1,2,6` |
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
| `auto` or `first` | Show first non-zero fan (default) | `2070` |
| `all` | Show all fans with separator | `2070 \| 1925 \| 4440` |
| `active` | Show only fans with RPM > 0 | `2070 \| 1925 \| 4440` |
| `1,2,6` | Show specific fans by number | `2070 / 1925 / 4440` |
| `6` | Show single specific fan | `4440` |

## Usage Examples

### Show All Active Fans

Display only fans with RPM > 0 separated by " | ":

```bash
set -g @powerkit_plugin_fan_selection "active"
set -g @powerkit_plugin_fan_separator " | "
```

**Result**: `2070 | 1925 | 4440`

### Show All Fans

Display all fans (including idle ones) separated by " | ":

```bash
set -g @powerkit_plugin_fan_selection "all"
set -g @powerkit_plugin_fan_separator " | "
```

**Result**: `2070 | 1925 | 0 | 0 | 4440 | 0`

### Show Specific Fans

Display only fans 1, 2, and 6 with custom separator:

```bash
set -g @powerkit_plugin_fan_selection "1,2,6"
set -g @powerkit_plugin_fan_separator " / "
```

**Result**: `2070 / 1925 / 4440`

### Show Single Fan

Display only the highest speed fan (fan 6):

```bash
set -g @powerkit_plugin_fan_selection "6"
```

**Result**: `4440`

### Compact Display

Show only active fans in thousands format with minimal separator:

```bash
set -g @powerkit_plugin_fan_selection "active"
set -g @powerkit_plugin_fan_format "krpm"
set -g @powerkit_plugin_fan_separator " "
```

**Result**: `2.1k 1.9k 4.4k`

## Identifying Fan Numbers

To find which fan numbers are available on your system:

### Linux

```bash
# List all available fans
sensors | grep fan

# Or check hwmon directly
for f in /sys/class/hwmon/hwmon*/fan*_input; do
    num="${f##*/fan}"; num="${num%_input}"
    rpm=$(cat "$f" 2>/dev/null)
    echo "Fan $num: $rpm RPM"
done
```

**Example output:**
```
Fan 1: 1800 RPM
Fan 2: 1923 RPM
Fan 4: 0 RPM
Fan 5: 0 RPM
Fan 6: 4455 RPM
Fan 7: 0 RPM
```

In this example, fans 1, 2, and 6 are active. You could configure:
```bash
set -g @powerkit_plugin_fan_selection "1,2,6"
```

### macOS

```bash
# With osx-cpu-temp
osx-cpu-temp -f

# With istats
istats fan
```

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
