# Global Configuration

Configure the overall appearance and behavior of your Tokyo Night status bar.

## Status Bar Layout

### Plugin Selection

Choose which plugins to display (comma-separated list):

```bash
set -g @theme_plugins 'datetime,weather,battery,cpu,memory'
```

**Tips:**
- Order matters: Plugins appear in the order you list them
- Start minimal: Add plugins gradually to find your ideal setup
- Performance: More plugins = slightly slower updates

See [Plugin System Overview](Plugin-System-Overview) for all available plugins.

### Status Bar Position

Control status bar placement and visibility:

```bash
# Show/hide status bar (on, off, 2, 3, 4, 5)
set -g @theme_status 'on'

# Status bar position (top, bottom)
set -g @theme_status_position 'bottom'

# Status bar alignment (left, centre, right)
set -g @theme_status_justify 'left'
```

## Separators

Customize the separator characters between status elements.

### Left Separator

```bash
# Powerline style (default)
set -g @theme_left_separator ''

# Alternative styles
set -g @theme_left_separator ''  # Rounded
set -g @theme_left_separator ''  # Arrow
set -g @theme_left_separator '|'   # Simple pipe
set -g @theme_left_separator ''    # No separator
```

### Right Separator

```bash
# Powerline style (default)
set -g @theme_right_separator ''

# Alternative styles
set -g @theme_right_separator ''  # Rounded
set -g @theme_right_separator ''  # Arrow
set -g @theme_right_separator '|'   # Simple pipe
set -g @theme_right_separator ''    # No separator
```

**Note:** Powerline separators require a [Nerd Font](https://www.nerdfonts.com/) to display correctly.

## Session Configuration

### Session Icon

The session icon appears in the left status bar:

```bash
# Auto-detect OS icon (default)
set -g @theme_session_icon 'auto'

# Manual icons
set -g @theme_session_icon ''  # macOS
set -g @theme_session_icon ''  # Linux
set -g @theme_session_icon ''  # Windows
set -g @theme_session_icon ''  # Custom
```

**Auto-detection** (recommended):
When set to `auto`, the theme detects your OS and shows the appropriate icon:
- macOS: 
- Ubuntu: 
- Debian: 
- Arch: 
- Fedora: 
- CentOS: 
- Generic Linux: 

The detected icon is cached for 24 hours for performance.

### Window Status

Configure how windows are displayed:

```bash
# Current window format
set -g @theme_window_status_current_format '#I #W'

# Inactive window format
set -g @theme_window_status_format '#I #W'
```

**Format placeholders:**
- `#I` - Window index
- `#W` - Window name
- `#F` - Window flags (*, -, Z)

## Date & Time Format

### Left Status (Session info)

```bash
# Default: shows session name and window info
set -g @theme_status_left '#S'

# Custom format with icons
set -g @theme_status_left ' #S  #I:#W'
```

### Right Status (Plugins)

The right status is automatically built from enabled plugins, but you can override:

```bash
# Manual override (not recommended)
set -g @theme_status_right 'Custom status here'
```

**Recommendation:** Use `@theme_plugins` instead for proper plugin integration.

## Length Limits

Control the maximum length of status sections:

```bash
# Left status max length
set -g @theme_status_left_length 100

# Right status max length  
set -g @theme_status_right_length 100
```

Increase if your status gets truncated with many plugins.

## Display Settings

### Intervals

Update frequency for the entire status bar:

```bash
# Update interval in seconds (default: 2)
set -g @theme_status_interval 2
```

**Note:** Individual plugins have their own cache TTLs for performance. This controls the tmux refresh rate.

### Cache Management

Configure the interactive cache clearing system:

```bash
# Cache clear keybinding (default: Q)
set -g @theme_plugin_cache_clear_key 'Q'

# Alternative keybindings
set -g @theme_plugin_cache_clear_key 'R'  # prefix + R
set -g @theme_plugin_cache_clear_key 'C'  # prefix + C
```

**Usage:** Press `prefix + Q` (or your configured key) to instantly clear all plugin caches and refresh the status bar.

### Visual Style

```bash
# Enable/disable activity monitoring
set -g @theme_monitor_activity on

# Bell action
set -g @theme_bell_action any

# Visual bell
set -g @theme_visual_bell off
```

## Complete Example

A full configuration example:

```bash
# Theme variation
set -g @theme_variation 'night'

# Status bar
set -g @theme_status 'on'
set -g @theme_status_position 'bottom'
set -g @theme_status_justify 'left'

# Separators
set -g @theme_left_separator ''
set -g @theme_right_separator ''

# Session
set -g @theme_session_icon 'auto'

# Plugins
set -g @theme_plugins 'datetime,weather,battery,cpu,memory,git'

# Updates
set -g @theme_status_interval 2

# TPM
run '~/.tmux/plugins/tpm/tpm'
```

## Related

- [Plugin System Overview](Plugin-System-Overview) - Available plugins and their options
- [Custom Colors & Theming](Custom-Colors-Theming) - Advanced color customization
- [Performance & Caching](Performance-Caching) - Optimize update intervals
- [Quick Start](Quick-Start) - Basic setup examples
