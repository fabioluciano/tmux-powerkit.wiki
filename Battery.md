# Battery Plugin

Display battery status with intelligent thresholds and charging indicators.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `pmset` (macOS) | Yes (macOS) | Power management utility (built-in on macOS) |
| `upower` (Linux) | Yes (Linux) | Power management interface |

Note: On Linux, falls back to `acpi` if `upower` is not available.

## Basic Usage

```bash
set -g @powerkit_plugins 'battery'
```

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_battery_icon` | `󰁹` | Normal battery icon |
| `@powerkit_plugin_battery_icon_low` | `󰂃` | Low battery icon |
| `@powerkit_plugin_battery_icon_charging` | `󰂄` | Charging icon |
| `@powerkit_plugin_battery_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_battery_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_battery_cache_ttl` | `45` | Cache time in seconds |
| `@powerkit_plugin_battery_display_mode` | `percentage` | Display mode: `percentage`, `time` |
| `@powerkit_plugin_battery_low_threshold` | `30` | Low battery threshold (%) |
| `@powerkit_plugin_battery_low_accent_color` | `error` | Low battery accent color |
| `@powerkit_plugin_battery_low_accent_color_icon` | `error-strong` | Low battery icon color |
| `@powerkit_plugin_battery_warning_threshold` | `50` | Warning threshold (%) |
| `@powerkit_plugin_battery_warning_accent_color` | `warning` | Warning accent color |
| `@powerkit_plugin_battery_warning_accent_color_icon` | `warning-strong` | Warning icon color |
| `@powerkit_plugin_battery_display_condition` | `always` | Condição para exibir o plugin (`always`, `gt`, `lt`, `le`, `ge`, `eq`, `ne`) |
| `@powerkit_plugin_battery_display_threshold` |  | Valor de referência para a condição de exibição |
| `@powerkit_plugin_battery_hide_when_full_and_charging` | `false` | Oculta o plugin quando estiver 100% e carregando |

## Configuration Examples

### Display Mode

```bash
# percentage (default) - Shows "85%"
set -g @powerkit_plugin_battery_display_mode 'percentage'

# time - Shows remaining time "2h 30m"
set -g @powerkit_plugin_battery_display_mode 'time'
```

### Icons

```bash
# Normal battery icon
set -g @powerkit_plugin_battery_icon '󰁹'

# Low battery icon
set -g @powerkit_plugin_battery_icon_low '󰂃'

# Charging icon
set -g @powerkit_plugin_battery_icon_charging '󰂄'
```

### Colors

```bash
# Normal state
set -g @powerkit_plugin_battery_accent_color 'secondary'
set -g @powerkit_plugin_battery_accent_color_icon 'active'

# Warning state (50% and below)
set -g @powerkit_plugin_battery_warning_threshold '50'
set -g @powerkit_plugin_battery_warning_accent_color 'warning'
set -g @powerkit_plugin_battery_warning_accent_color_icon 'warning-strong'

# Low/Critical state (30% and below)
set -g @powerkit_plugin_battery_low_threshold '30'
set -g @powerkit_plugin_battery_low_accent_color 'error'
set -g @powerkit_plugin_battery_low_accent_color_icon 'error-strong'
```

### Cache

```bash
# Cache TTL in seconds (default: 45)
set -g @powerkit_plugin_battery_cache_ttl '45'
```

### Exemplo: Exibir apenas quando abaixo de 20%

```bash
# Só mostra o plugin quando a bateria está abaixo de 20%
set -g @powerkit_plugin_battery_display_condition 'le'
set -g @powerkit_plugin_battery_display_threshold '20'
```

### Exemplo: Ocultar quando 100% e carregando

```bash
# Não mostra o plugin se estiver 100% e ligado à energia
set -g @powerkit_plugin_battery_hide_when_full_and_charging 'true'
```

## Threshold Behavior

The plugin uses a 3-tier threshold system:

1. **Normal** (above warning threshold): Default colors
2. **Warning** (between low and warning): Yellow/warning colors
3. **Low/Critical** (below low threshold): Red/error colors

Example with defaults:
- 100% - 51%: Normal (secondary/active)
- 50% - 31%: Warning (warning/warning-strong)
- 30% - 0%: Critical (error/error-strong)

## Platform Support

| Platform | Support | Notes |
|----------|---------|-------|
| Linux | ✅ | Uses `acpi` or `upower` |
| macOS | ✅ | Uses `pmset` |
| WSL | ✅ | Uses host battery via `/sys/class/power_supply/` |

### Linux Requirements

```bash
# Install acpi (recommended)
apt install acpi

# Or upower
apt install upower
```

## Example Configurations

### Show Time Remaining

```bash
set -g @powerkit_plugin_battery_display_mode 'time'
```

### Custom Thresholds

```bash
# Warning at 40%, critical at 20%
set -g @powerkit_plugin_battery_warning_threshold '40'
set -g @powerkit_plugin_battery_low_threshold '20'
```

### High Visibility Low Battery

```bash
set -g @powerkit_plugin_battery_low_accent_color 'error'
set -g @powerkit_plugin_battery_low_accent_color_icon 'error-strong'
set -g @powerkit_plugin_battery_icon_low '󰂃'
```

## All Options

| Option | Default | Description |
|--------|---------|-------------|
| `icon` | `󰁹` | Normal battery icon |
| `icon_low` | `󰂃` | Low battery icon |
| `icon_charging` | `󰂄` | Charging icon |
| `accent_color` | `secondary` | Normal content background |
| `accent_color_icon` | `active` | Normal icon background |
| `display_mode` | `percentage` | `percentage` or `time` |
| `warning_threshold` | `50` | Warning threshold (%) |
| `warning_accent_color` | `warning` | Warning content background |
| `warning_accent_color_icon` | `warning-strong` | Warning icon background |
| `low_threshold` | `30` | Critical threshold (%) |
| `low_accent_color` | `error` | Critical content background |
| `low_accent_color_icon` | `error-strong` | Critical icon background |
| `cache_ttl` | `45` | Cache time in seconds |
