# CPU Plugin

Display CPU usage with dynamic threshold-based colors.

## Basic Usage

```bash
set -g @powerkit_plugins 'cpu'
```

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_cpu_icon` | `` | CPU icon |
| `@powerkit_plugin_cpu_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_cpu_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_cpu_cache_ttl` | `5` | Cache time in seconds |
| `@powerkit_plugin_cpu_warning_threshold` | `70` | Warning threshold (%) |
| `@powerkit_plugin_cpu_critical_threshold` | `90` | Critical threshold (%) |
| `@powerkit_plugin_cpu_warning_accent_color` | `warning` | Warning accent color |
| `@powerkit_plugin_cpu_warning_accent_color_icon` | `warning-strong` | Warning icon color |
| `@powerkit_plugin_cpu_critical_accent_color` | `error` | Critical accent color |
| `@powerkit_plugin_cpu_critical_accent_color_icon` | `error-strong` | Critical icon color |

## Configuration Examples

### Icon

```bash
set -g @powerkit_plugin_cpu_icon ''
```

### Colors

```bash
# Normal state
set -g @powerkit_plugin_cpu_accent_color 'secondary'
set -g @powerkit_plugin_cpu_accent_color_icon 'active'

# Warning state (70%+)
set -g @powerkit_plugin_cpu_warning_threshold '70'
set -g @powerkit_plugin_cpu_warning_accent_color 'warning'
set -g @powerkit_plugin_cpu_warning_accent_color_icon 'warning-strong'

# Critical state (90%+)
set -g @powerkit_plugin_cpu_critical_threshold '90'
set -g @powerkit_plugin_cpu_critical_accent_color 'error'
set -g @powerkit_plugin_cpu_critical_accent_color_icon 'error-strong'
```

### Cache

```bash
# Cache TTL in seconds (default: 5)
set -g @powerkit_plugin_cpu_cache_ttl '5'
```

## Threshold Behavior

The plugin uses a 3-tier threshold system:

1. **Normal** (below warning threshold): Default colors
2. **Warning** (between warning and critical): Yellow/warning colors
3. **Critical** (above critical threshold): Red/error colors

## Platform Support

| Platform | Support | Method |
|----------|---------|--------|
| Linux | ✅ | `/proc/stat` |
| macOS | ✅ | `ps` command |
| WSL | ✅ | `/proc/stat` |

## Example Configurations

### Lower Thresholds

```bash
# More sensitive to CPU usage
set -g @powerkit_plugin_cpu_warning_threshold '50'
set -g @powerkit_plugin_cpu_critical_threshold '80'
```

### Faster Updates

```bash
# Update every second
set -g @powerkit_plugin_cpu_cache_ttl '1'
```

### Custom Icon

```bash
set -g @powerkit_plugin_cpu_icon '󰻠'
```

## All Options

| Option | Default | Description |
|--------|---------|-------------|
| `icon` | `` | CPU icon |
| `accent_color` | `secondary` | Normal content background |
| `accent_color_icon` | `active` | Normal icon background |
| `warning_threshold` | `70` | Warning threshold (%) |
| `warning_accent_color` | `warning` | Warning content background |
| `warning_accent_color_icon` | `warning-strong` | Warning icon background |
| `critical_threshold` | `90` | Critical threshold (%) |
| `critical_accent_color` | `error` | Critical content background |
| `critical_accent_color_icon` | `error-strong` | Critical icon background |
| `cache_ttl` | `5` | Cache time in seconds |
