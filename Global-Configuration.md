# Global Configuration

Configure the overall appearance and behavior of your PowerKit status bar.

## Core Options Reference

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_theme` | `tokyo-night` | Theme family |
| `@powerkit_theme_variant` | `night` | Theme variant |
| `@powerkit_plugins` | `datetime,hostname,git,battery,cpu,memory` | Active plugins (comma-separated) |
| `@powerkit_transparent` | `false` | Enable transparent status bar |
| `@powerkit_bar_layout` | `single` | Status bar layout |
| `@powerkit_disable_plugins` | `0` | Disable all plugins |
| `@powerkit_status_left_length` | `100` | Left status max length |
| `@powerkit_status_right_length` | `1000` | Right status max length |
| `@powerkit_separator_style` | `rounded` | Separator style (`rounded` or `normal`) |
| `@powerkit_elements_spacing` | `false` | Element spacing (`false`, `both`, `windows`, `plugins`) |
| `@powerkit_left_separator` | `` | Left separator character |
| `@powerkit_right_separator` | `` | Right separator character |
| `@powerkit_left_separator_inverse` | `` | Inverse left separator |
| `@powerkit_right_separator_inverse` | `` | Inverse right separator |
| `@powerkit_session_icon` | `auto` | Session icon (or `auto` for OS detection) |
| `@powerkit_session_prefix_color` | `warning` | Session color when prefix is pressed |
| `@powerkit_session_copy_mode_color` | `accent` | Session color when in copy mode |
| `@powerkit_session_normal_color` | `success` | Session color in normal state |
| `@powerkit_active_window_icon` | `` | Active window icon |
| `@powerkit_inactive_window_icon` | `` | Inactive window icon |
| `@powerkit_zoomed_window_icon` | `` | Zoomed window icon |
| `@powerkit_pane_synchronized_icon` | `✵` | Synchronized panes icon |

## Theme Selection

### Theme and Variant

### Theme and Variant

```bash
# Theme family (tokyo-night, kiribyte)
set -g @powerkit_theme 'tokyo-night'

# Theme variant (night, storm, moon, day for tokyo-night; dark for kiribyte)
set -g @powerkit_theme_variant 'night'
```

See [Theme Variations](Theme-Variations) for all available themes.

## Plugin Selection

Choose which plugins to display (comma-separated list):

```bash
set -g @powerkit_plugins 'datetime,weather,battery,cpu,memory'
```

**Tips:**
- Order matters: Plugins appear in the order you list them
- Start minimal: Add plugins gradually to find your ideal setup
- Performance: More plugins = slightly slower updates

See [Plugin System Overview](Plugin-System-Overview) for all available plugins.

## Transparency

Enable transparent status bar for a floating look:

```bash
set -g @powerkit_transparent 'true'
```

When enabled:
- Status bar background becomes transparent
- Inverse separators are used between plugins
- Plugins appear to float on your terminal background

## Status Bar Layout

Choose how to arrange the status bar components:

```bash
# Single line layout (default) - windows and plugins on same line
set -g @powerkit_bar_layout 'single'

# Double line layout - windows on top, plugins on bottom
set -g @powerkit_bar_layout 'double'
```

### Layout Comparison

**Single Layout (default):**
```
[session] [windows...] [plugins...]
```

**Double Layout:**
```
[session] [windows...]
                    [plugins...]
```

The double layout is useful when you have many windows or plugins and want to prevent the status bar from becoming too crowded.

## Separators

Customize the separator style and characters between status elements.

### Separator Style

Choose between rounded (pill effect) or normal (powerline arrows) separators:

```bash
# Rounded/pill style (default) - smooth curves at start/end
set -g @powerkit_separator_style 'rounded'

# Normal powerline style - arrows at start/end
set -g @powerkit_separator_style 'normal'
```

### Available Separators

```bash
# Powerline style (default)
set -g @powerkit_left_separator ''
set -g @powerkit_right_separator ''

# Rounded
set -g @powerkit_left_separator ''
set -g @powerkit_right_separator ''

# Arrow
set -g @powerkit_left_separator ''
set -g @powerkit_right_separator ''

# Simple pipe
set -g @powerkit_left_separator '|'
set -g @powerkit_right_separator '|'

# No separator
set -g @powerkit_left_separator ''
set -g @powerkit_right_separator ''
```

### Inverse Separators

Used in transparent mode for proper visual appearance:

```bash
set -g @powerkit_left_separator_inverse ''
set -g @powerkit_right_separator_inverse ''
```

**Note:** Powerline separators require a [Nerd Font](https://www.nerdfonts.com/) to display correctly.

### Element Spacing

Add visual spacing (gaps) between status bar elements for a more spacious, modern look:

```bash
# No spacing (default) - elements are directly connected
set -g @powerkit_elements_spacing 'false'

# Spacing between windows AND plugins
set -g @powerkit_elements_spacing 'both'

# Spacing only between windows
set -g @powerkit_elements_spacing 'windows'

# Spacing only between plugins
set -g @powerkit_elements_spacing 'plugins'
```

**Visual Comparison:**

Without spacing (`false`):
```
[session][win1][win2][win3][plugin1][plugin2][plugin3]
```

With window spacing (`windows`):
```
[session] [win1] [win2] [win3][plugin1][plugin2][plugin3]
```

With plugin spacing (`plugins`):
```
[session][win1][win2][win3] [plugin1] [plugin2] [plugin3]
```

With both spacing (`both`):
```
[session] [win1] [win2] [win3] [plugin1] [plugin2] [plugin3]
```

**How it works:**
- Spacing adds a small gap (background-colored segment) between elements
- In transparent mode, gaps use the terminal background
- In normal mode, gaps use the theme's surface color
- Each element still maintains its powerline separator for visual continuity

**When to use:**
- `windows` - When you have many windows and want to distinguish them clearly
- `plugins` - When you have many plugins and want better visual separation
- `both` - For a modern, spacious look with maximum clarity (recommended for wide monitors)
- `false` - For compact status bar or narrow terminals

## Session Configuration

### Session Icon

The session icon appears in the left status bar:

```bash
# Auto-detect OS icon (default)
set -g @powerkit_session_icon 'auto'

# Manual icons
set -g @powerkit_session_icon ''  # macOS
set -g @powerkit_session_icon ''  # Linux
set -g @powerkit_session_icon ''  # Custom
```

**Auto-detection** (recommended):
When set to `auto`, PowerKit detects your OS and shows the appropriate icon:
- macOS: 
- Ubuntu: 
- Debian: 
- Arch: 
- Fedora: 
- CentOS: 
- Generic Linux: 

### Session State Colors

The session indicator changes color based on the current state (icon remains the same):

```bash
# Color when prefix key is pressed (default: warning/yellow)
set -g @powerkit_session_prefix_color 'warning'

# Color when in copy mode (default: accent/purple)
set -g @powerkit_session_copy_mode_color 'accent'

# Color in normal state (default: success/green)
set -g @powerkit_session_normal_color 'success'
```

**State Priority:** prefix > copy mode > normal

**Available colors:** Any semantic color from your theme (`success`, `warning`, `error`, `accent`, `primary`, `secondary`, etc.)

## Window Configuration

### Window Icons

```bash
# Active window icon
set -g @powerkit_active_window_icon ''

# Inactive window icon  
set -g @powerkit_inactive_window_icon ''

# Zoomed window icon
set -g @powerkit_zoomed_window_icon ''

# Synchronized panes icon
set -g @powerkit_pane_synchronized_icon '✵'
```

### Window Titles

```bash
# Active window title format
set -g @powerkit_active_window_title '#W '

# Inactive window title format
set -g @powerkit_inactive_window_title '#W '
```

**Format placeholders:**
- `#I` - Window index
- `#W` - Window name
- `#F` - Window flags (*, -, Z)

### Window Colors

Using semantic color names:

```bash
# Active window number background
set -g @powerkit_active_window_number_bg 'accent'

# Active window content background
set -g @powerkit_active_window_content_bg 'primary'

# Inactive window number background
set -g @powerkit_inactive_window_number_bg 'border-subtle'

# Inactive window content background
set -g @powerkit_inactive_window_content_bg 'border'
```

### Window Styles

```bash
# Style for windows with activity
set -g @powerkit_window_with_activity_style 'italics'

# Bell style
set -g @powerkit_status_bell_style 'bold'
```

## Pane Borders

```bash
# Active pane border color
set -g @powerkit_active_pane_border_style 'border-strong'

# Inactive pane border color
set -g @powerkit_inactive_pane_border_style 'surface'
```

## Status Bar Lengths

Control the maximum length of status sections:

```bash
# Left status max length
set -g @powerkit_status_left_length '100'

# Right status max length  
set -g @powerkit_status_right_length '1000'
```

Increase if your status gets truncated with many plugins.

Lower values = more responsive but higher CPU usage.

## Helper Keybindings

### Options Viewer

```bash
# Key to open options viewer (prefix + key)
set -g @powerkit_options_key '?'
set -g @powerkit_options_width '80%'
set -g @powerkit_options_height '80%'
```

### Keybindings Viewer

```bash
# Key to open keybindings viewer
set -g @powerkit_keybindings_key 'B'
set -g @powerkit_keybindings_width '80%'
set -g @powerkit_keybindings_height '80%'
```

### Cache Clear

```bash
# Key to clear all plugin caches
set -g @powerkit_plugin_cache_clear_key 'Q'
```

## Complete Example

```bash
# ~/.tmux.conf

# Theme
set -g @powerkit_theme 'tokyo-night'
set -g @powerkit_theme_variant 'night'

# Transparency
set -g @powerkit_transparent 'false'

# Plugins
set -g @powerkit_plugins 'datetime,git,kubernetes,cpu,memory,battery'

# Session
set -g @powerkit_session_icon 'auto'

# Separators
set -g @powerkit_separator_style 'rounded'
set -g @powerkit_elements_spacing 'false'
set -g @powerkit_left_separator ''
set -g @powerkit_right_separator ''

# Status lengths
set -g @powerkit_status_left_length '100'
set -g @powerkit_status_right_length '1000'

# Load TPM
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'fabioluciano/tmux-powerkit'
run '~/.tmux/plugins/tpm/tpm'
```

## Next Steps

- [Plugin System Overview](Plugin-System-Overview) - Configure individual plugins
- [Custom Colors & Theming](Custom-Colors-Theming) - Advanced color customization
- [Interactive Keybindings](Interactive-Keybindings) - Learn about interactive features
