# Memory Plugin

Display RAM usage with dynamic threshold-based colors.

## Basic Usage

```bash
set -g @powerkit_plugins 'memory'
```

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_memory_icon` | `` | Memory icon |
| `@powerkit_plugin_memory_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_memory_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_memory_format` | `percent` | Display format: `percent`, `used`, `free`, `both` |
| `@powerkit_plugin_memory_cache_ttl` | `5` | Cache time in seconds |
| `@powerkit_plugin_memory_warning_threshold` | `70` | Warning threshold (%) |
| `@powerkit_plugin_memory_critical_threshold` | `90` | Critical threshold (%) |
| `@powerkit_plugin_memory_warning_accent_color` | `warning` | Warning accent color |
| `@powerkit_plugin_memory_warning_accent_color_icon` | `warning-strong` | Warning icon color |
| `@powerkit_plugin_memory_critical_accent_color` | `error` | Critical accent color |
| `@powerkit_plugin_memory_critical_accent_color_icon` | `error-strong` | Critical icon color |

## Configuration Examples

### Format

```bash
# percent (default) - Shows "65%"
set -g @powerkit_plugin_memory_format 'percent'

# used - Shows "8.5G"
set -g @powerkit_plugin_memory_format 'used'

# free - Shows "7.5G"
set -g @powerkit_plugin_memory_format 'free'

# both - Shows "8.5G/16G"
set -g @powerkit_plugin_memory_format 'both'
```

### Icon

```bash
set -g @powerkit_plugin_memory_icon ''
```

### Colors

```bash
# Normal state
set -g @powerkit_plugin_memory_accent_color 'secondary'
set -g @powerkit_plugin_memory_accent_color_icon 'active'

# Warning state (70%+)
set -g @powerkit_plugin_memory_warning_threshold '70'
set -g @powerkit_plugin_memory_warning_accent_color 'warning'
set -g @powerkit_plugin_memory_warning_accent_color_icon 'warning-strong'

# Critical state (90%+)
set -g @powerkit_plugin_memory_critical_threshold '90'
set -g @powerkit_plugin_memory_critical_accent_color 'error'
set -g @powerkit_plugin_memory_critical_accent_color_icon 'error-strong'
```

### Cache

```bash
# Cache TTL in seconds (default: 5)
set -g @powerkit_plugin_memory_cache_ttl '5'
```

## Threshold Behavior

The plugin uses a 3-tier threshold system based on percentage used:

1. **Normal** (below warning threshold): Default colors
2. **Warning** (between warning and critical): Yellow/warning colors
3. **Critical** (above critical threshold): Red/error colors

## Platform Support

| Platform | Support | Method |
|----------|---------|--------|
| Linux | ✅ | `/proc/meminfo` |
| macOS | ✅ | `vm_stat` |
| WSL | ✅ | `/proc/meminfo` |

## Example Configurations

### Show Used/Total

```bash
set -g @powerkit_plugin_memory_format 'both'
```

### Lower Thresholds

```bash
# More sensitive to memory usage
set -g @powerkit_plugin_memory_warning_threshold '60'
set -g @powerkit_plugin_memory_critical_threshold '80'
```

### Faster Updates

```bash
# Update every 2 seconds
set -g @powerkit_plugin_memory_cache_ttl '2'
```

## All Options

| Option | Default | Description |
|--------|---------|-------------|
| `icon` | `` | Memory icon |
| `format` | `percent` | `percent`, `used`, `free`, or `both` |
| `accent_color` | `secondary` | Normal content background |
| `accent_color_icon` | `active` | Normal icon background |
| `warning_threshold` | `70` | Warning threshold (%) |
| `warning_accent_color` | `warning` | Warning content background |
| `warning_accent_color_icon` | `warning-strong` | Warning icon background |
| `critical_threshold` | `90` | Critical threshold (%) |
| `critical_accent_color` | `error` | Critical content background |
| `critical_accent_color_icon` | `error-strong` | Critical icon background |
| `cache_ttl` | `5` | Cache time in seconds |
