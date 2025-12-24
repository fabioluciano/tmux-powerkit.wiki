# Configuration

Complete reference for all PowerKit configuration options.

## Global Options

### Plugin Selection

```bash
# Comma-separated list of plugins to enable
set -g @powerkit_plugins "battery,cpu,memory,datetime"
```

### Theme Configuration

```bash
set -g @powerkit_theme "tokyo-night"           # Theme name
set -g @powerkit_theme_variant "night"         # Theme variant
set -g @powerkit_transparent "false"           # Transparent backgrounds
```

### Separators

```bash
set -g @powerkit_separator_style "normal"      # normal, rounded, flame, pixel, honeycomb, none
set -g @powerkit_edge_separator_style "same"   # same, or specific style
set -g @powerkit_elements_spacing "false"      # false, true, both, windows, plugins
```

### Status Bar

```bash
set -g @powerkit_status_interval "5"           # Refresh interval in seconds
```

### Keybindings

```bash
set -g @powerkit_options_key "C-e"             # Options viewer
set -g @powerkit_keybindings_key "C-y"         # Keybindings viewer
set -g @powerkit_theme_selector_key "C-r"      # Theme selector
set -g @powerkit_cache_clear_key "C-d"         # Clear cache
```

### Conflict Resolution

```bash
# Action when keybinding conflicts with existing bindings
# warn: Show notification but still bind
# skip: Don't bind if conflict exists
# force: Override existing binding
set -g @powerkit_keybinding_conflict_action "warn"
```

### Debugging

```bash
set -g @powerkit_debug "false"                 # Enable debug logging
```

## Plugin Options

Each plugin supports these common options:

```bash
set -g @powerkit_plugin_<name>_icon ""         # Plugin icon
set -g @powerkit_plugin_<name>_cache_ttl "60"  # Cache duration in seconds
set -g @powerkit_plugin_<name>_show_only_on_threshold "false"  # Only show when threshold exceeded
```

### Threshold-Based Plugins

Plugins like `battery`, `cpu`, `memory`, `disk` support thresholds:

```bash
set -g @powerkit_plugin_cpu_warning_threshold "70"
set -g @powerkit_plugin_cpu_critical_threshold "90"
```

### API-Based Plugins

Plugins that call external APIs support timeouts:

```bash
set -g @powerkit_plugin_weather_timeout "5"    # Request timeout in seconds
set -g @powerkit_plugin_weather_cache_ttl "3600"
```

## Option Types

| Type | Description | Example |
|------|-------------|---------|
| `string` | Text value | `"value"` |
| `number` | Numeric value | `"30"` |
| `bool` | Boolean | `"true"` or `"false"` |
| `color` | Hex color | `"#ff0000"` |
| `icon` | Icon character | `""` |
| `key` | Keybinding | `"C-e"` |
| `path` | File path | `"/path/to/file"` |
| `enum` | Predefined values | `"warn"` |

## Environment Variables

```bash
export POWERKIT_DEBUG=true                     # Enable debug mode
export POWERKIT_ROOT=/path/to/powerkit         # Override installation path
```

## Cache Management

PowerKit caches plugin data to improve performance:

```bash
# Clear all cache
prefix + C-d

# Or manually
rm -rf ~/.cache/tmux-powerkit/
```

## Segment Templates

Customize how segments are rendered:

```bash
set -g @powerkit_segment_template "{sep_left}{icon_section}{content_section}{sep_right}"
```

Template variables:
- `{sep_left}`, `{sep_right}` - Separators
- `{icon}`, `{content}` - Icon and text
- `{icon_section}`, `{content_section}` - Complete sections with colors

## Related

- [Quick Start](Quick-Start) - Basic setup
- [Themes](Themes) - Theme configuration
- [Keybindings](Keybindings) - Keybinding configuration
