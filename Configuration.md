# Configuration

Complete reference for all PowerKit global configuration options.

> **📋 Quick Reference:** A complete configuration file with all options is available at [`powerkit-options.conf`](assets/powerkit-options.conf). Copy the options you need to your `~/.tmux.conf`.

## Table of Contents

- [Plugin Selection](#plugin-selection)
- [Theme Configuration](#theme-configuration)
- [Status Bar](#status-bar)
- [Separators](#separators)
- [Session](#session)
- [Window](#window)
- [Pane](#pane)
- [Clock](#clock)
- [Keybindings](#keybindings)
- [Cache Management](#cache-management)
- [Advanced Options](#advanced-options)
- [Environment Variables](#environment-variables)

---

## Plugin Selection

```bash
# Comma-separated list of plugins to enable
set -g @powerkit_plugins "datetime,battery,cpu,memory,hostname,git"
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_plugins` | string | `"datetime,battery,cpu,memory,hostname,git"` | Comma-separated list of plugins to display |

See [available plugins](Home#available-plugins) for the complete list.

---

## Theme Configuration

```bash
set -g @powerkit_theme "tokyo-night"
set -g @powerkit_theme_variant "night"
set -g @powerkit_transparent "false"
set -g @powerkit_custom_theme_path ""
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_theme` | string | `"tokyo-night"` | Theme name |
| `@powerkit_theme_variant` | string | `"night"` | Theme variant (depends on theme) |
| `@powerkit_transparent` | bool | `"false"` | Use transparent backgrounds |
| `@powerkit_custom_theme_path` | path | `""` | Path to custom theme file |

### Available Themes

| Theme | Variants |
|-------|----------|
| `tokyo-night` | `night`, `storm`, `day` |
| `catppuccin` | `mocha`, `macchiato`, `frappe`, `latte` |
| `rose-pine` | `main`, `moon`, `dawn` |
| `dracula` | `dark` |
| `nord` | `dark` |
| `gruvbox` | `dark`, `light` |
| `solarized` | `dark`, `light` |
| `onedark` | `dark` |
| `everforest` | `dark`, `light` |
| `kanagawa` | `dragon`, `lotus` |
| `github` | `dark`, `light` |
| `pastel` | `dark`, `light` |
| `kiribyte` | `dark`, `light` |

See [Themes](Themes) for detailed theme documentation.

---

## Status Bar

```bash
set -g @powerkit_status_interval "5"
set -g @powerkit_status_position "top"
set -g @powerkit_status_justify "left"
set -g @powerkit_bar_layout "single"
set -g @powerkit_status_order "session,plugins"
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_status_interval` | number | `"5"` | Status bar refresh interval (seconds) |
| `@powerkit_status_position` | enum | `"top"` | Status bar position: `top`, `bottom` |
| `@powerkit_status_justify` | enum | `"left"` | Window list alignment: `left`, `centre`, `right` |
| `@powerkit_bar_layout` | enum | `"single"` | Status bar layout: `single`, `double` |
| `@powerkit_status_order` | string | `"session,plugins"` | Element order in status bar |

### Bar Layout

| Value | Description |
|-------|-------------|
| `single` | Traditional single status line with session, windows, and plugins |
| `double` | Two status lines: Line 0 = Session + Windows, Line 1 = Plugins |

### Status Order

Controls the order and layout of elements in the status bar.

**2-element orders** (auto-expanded with windows):

| Value | Description |
|-------|-------------|
| `session,plugins` | Session+windows on left, plugins on right (default) |
| `plugins,session` | Plugins on left, windows+session on right |

**3-element orders** enable **CENTERED layout**:

| Value | Description |
|-------|-------------|
| `session,windows,plugins` | Session LEFT, windows CENTER, plugins RIGHT |
| `plugins,windows,session` | Plugins LEFT, windows CENTER, session RIGHT |
| `session,plugins,windows` | Session LEFT, plugins CENTER, windows RIGHT |

Any element in the middle position will be automatically centered in the status bar

---

## Separators

```bash
set -g @powerkit_separator_style "normal"
set -g @powerkit_edge_separator_style "rounded"
set -g @powerkit_initial_separator_style ""
set -g @powerkit_elements_spacing "false"
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_separator_style` | enum | `"normal"` | Main separator style |
| `@powerkit_edge_separator_style` | enum | `"rounded"` | Edge/final separator style |
| `@powerkit_initial_separator_style` | enum | `""` | Initial separator style (empty = use edge style) |
| `@powerkit_elements_spacing` | enum | `"false"` | Add gaps between elements |

### Separator Styles

| Style | Right Glyph | Left Glyph | Description |
|-------|-------------|------------|-------------|
| `normal` | `` | `` | Solid powerline arrows |
| `rounded` | `` | `` | Rounded powerline |
| `slant` | `` | `` | Slanted diagonal |
| `slantup` | `` | `` | Upward slant |
| `trapezoid` | `` | `` | Trapezoid shape |
| `flame` | `` | `` | Flame/fire style |
| `pixel` | `` | `` | Pixelated blocks |
| `honeycomb` | `` | `` | Hexagonal pattern |
| `none` | (none) | (none) | No separators |

### Elements Spacing

| Value | Description |
|-------|-------------|
| `"false"` | No spacing (connected segments) |
| `"true"` | Spacing everywhere |
| `"both"` | Same as `true` |
| `"windows"` | Spacing only between windows |
| `"plugins"` | Spacing only between plugins |

---

## Session

```bash
set -g @powerkit_session_icon "auto"
set -g @powerkit_session_prefix_icon ""
set -g @powerkit_session_copy_icon ""
set -g @powerkit_session_command_icon ""
set -g @powerkit_session_search_icon ""
set -g @powerkit_session_normal_color "session-bg"
set -g @powerkit_session_prefix_color "session-prefix-bg"
set -g @powerkit_session_copy_mode_color "session-copy-bg"
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_session_icon` | string | `"auto"` | Session icon (`auto` = OS icon) |
| `@powerkit_session_prefix_icon` | icon | `` | Icon when prefix is pressed |
| `@powerkit_session_copy_icon` | icon | `` | Icon in copy mode |
| `@powerkit_session_command_icon` | icon | `` | Icon in command prompt mode |
| `@powerkit_session_search_icon` | icon | `` | Icon in search mode |
| `@powerkit_session_normal_color` | color | `"session-bg"` | Normal state background |
| `@powerkit_session_prefix_color` | color | `"session-prefix-bg"` | Prefix mode background |
| `@powerkit_session_copy_mode_color` | color | `"session-copy-bg"` | Copy mode background |

See [Session Contract](ContractSession) for more details.

---

## Window

### Window Icons

```bash
set -g @powerkit_active_window_icon ""
set -g @powerkit_inactive_window_icon ""
set -g @powerkit_zoomed_window_icon "󰊓"
set -g @powerkit_pane_synchronized_icon "✵"
set -g @powerkit_window_default_icon ""
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_active_window_icon` | icon | `` | Active window icon |
| `@powerkit_inactive_window_icon` | icon | `` | Inactive window icon |
| `@powerkit_zoomed_window_icon` | icon | `󰊓` | Zoomed pane indicator |
| `@powerkit_pane_synchronized_icon` | icon | `✵` | Synchronized panes indicator |
| `@powerkit_window_default_icon` | icon | `` | Default icon when no command match |

### Window Title

```bash
set -g @powerkit_active_window_title "#W"
set -g @powerkit_inactive_window_title "#W"
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_active_window_title` | string | `"#W"` | Active window title format |
| `@powerkit_inactive_window_title` | string | `"#W"` | Inactive window title format |

Title format supports tmux variables like `#W` (window name), `#I` (index), `#F` (flags).

### Window Index Icons

```bash
set -g @powerkit_window_index_icons "false"
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_window_index_icons` | bool | `"false"` | Use numeric icons instead of numbers |

When enabled, window indices 1-10 display as icons:

| Index | Icon | Index | Icon |
|-------|------|-------|------|
| 1 | 󰎤 | 6 | 󰎳 |
| 2 | 󰎧 | 7 | 󰎶 |
| 3 | 󰎪 | 8 | 󰎹 |
| 4 | 󰎭 | 9 | 󰎼 |
| 5 | 󰎱 | 10 | 󰽽 |

For indices > 10, the numeric value is displayed.

See [Window Contract](ContractWindow) for more details.

---

## Pane

```bash
set -g @powerkit_pane_border_lines "single"
set -g @powerkit_active_pane_border_color "pane-border-active"
set -g @powerkit_inactive_pane_border_color "pane-border-inactive"
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_pane_border_lines` | enum | `"single"` | Border style: `single`, `double`, `heavy`, `simple`, `number` |
| `@powerkit_active_pane_border_color` | color | `"pane-border-active"` | Active pane border color |
| `@powerkit_inactive_pane_border_color` | color | `"pane-border-inactive"` | Inactive pane border color |

---

## Clock

```bash
set -g @powerkit_clock_style "24"
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_clock_style` | enum | `"24"` | Clock format: `12` or `24` |

---

## Keybindings

### Helper Keybindings

```bash
set -g @powerkit_show_options_key "C-e"
set -g @powerkit_show_options_width "80%"
set -g @powerkit_show_options_height "80%"

set -g @powerkit_show_keybindings_key "C-y"
set -g @powerkit_show_keybindings_width "80%"
set -g @powerkit_show_keybindings_height "80%"

set -g @powerkit_theme_selector_key "C-r"

set -g @powerkit_cache_clear_key "M-x"

set -g @powerkit_log_viewer_key "M-l"
set -g @powerkit_log_viewer_width "90%"
set -g @powerkit_log_viewer_height "80%"

set -g @powerkit_reload_config_key "r"
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_show_options_key` | key | `"C-e"` | Options viewer (prefix + key) |
| `@powerkit_show_options_width` | string | `"80%"` | Options popup width |
| `@powerkit_show_options_height` | string | `"80%"` | Options popup height |
| `@powerkit_show_keybindings_key` | key | `"C-y"` | Keybindings viewer (prefix + key) |
| `@powerkit_show_keybindings_width` | string | `"80%"` | Keybindings popup width |
| `@powerkit_show_keybindings_height` | string | `"80%"` | Keybindings popup height |
| `@powerkit_theme_selector_key` | key | `"C-r"` | Theme selector (prefix + key) |
| `@powerkit_cache_clear_key` | key | `"M-x"` | Clear cache (prefix + key) |
| `@powerkit_log_viewer_key` | key | `"M-l"` | Log viewer (prefix + key) |
| `@powerkit_log_viewer_width` | string | `"90%"` | Log viewer popup width |
| `@powerkit_log_viewer_height` | string | `"80%"` | Log viewer popup height |
| `@powerkit_reload_config_key` | key | `"r"` | Reload tmux config (prefix + key) |

### Key Notation

| Notation | Meaning |
|----------|---------|
| `C-x` | Ctrl + x |
| `M-x` | Alt/Meta + x |
| `S-x` | Shift + x |

### Conflict Handling

```bash
set -g @powerkit_keybinding_conflict_action "warn"
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_keybinding_conflict_action` | enum | `"warn"` | Action when keybinding conflicts |

| Value | Behavior |
|-------|----------|
| `warn` | Show notification, still bind |
| `skip` | Don't bind if conflict exists |
| `ignore` | Don't check for conflicts |

See [Keybindings](Keybindings) for complete keybinding reference.

---

## Cache Management

PowerKit caches plugin data to improve performance.

### Lazy Loading (Stale-While-Revalidate)

PowerKit uses a Stale-While-Revalidate strategy to ensure the status bar never blocks on slow operations.

```bash
# Enable/disable lazy loading (default: true)
set -g @powerkit_lazy_loading "true"

# Stale multiplier - how long stale data can be shown (default: 3)
# With TTL=300s and multiplier=3, data up to 900s old can be returned
set -g @powerkit_stale_multiplier "3"
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_lazy_loading` | bool | `"true"` | Enable stale-while-revalidate for plugin data |
| `@powerkit_stale_multiplier` | number | `"3"` | Maximum staleness as multiple of TTL |

**How it works:**
- **FRESH** (age ≤ TTL): Return cached data immediately (normal colors)
- **STALE** (TTL < age ≤ TTL×3): Return stale data + refresh in background (darker colors)
- **VERY OLD** (age > TTL×3): Synchronous refresh (blocking)

**Visual Stale Indication:**

When displaying stale data, plugins show slightly darker background colors to provide visual feedback. The color variant is configurable:

```bash
# In your tmux.conf
set -g @powerkit_stale_color_variant "-darkest"  # Options: -darker, -darkest, -lighter, -lightest
```

### Clear Cache

```bash
# Via keybinding (default: prefix + Alt+x)
prefix + M-x

# Or manually via shell
rm -rf ~/.cache/tmux-powerkit/
```

### Cache TTL

Each plugin can configure its cache duration:

```bash
set -g @powerkit_plugin_<name>_cache_ttl "60"  # seconds
```

Common TTL values:
- Short: `60` (1 minute) - fast-changing data
- Medium: `300` (5 minutes) - moderate updates
- Long: `3600` (1 hour) - slow-changing data
- Day: `86400` (24 hours) - rarely changing data

See [Caching](Caching) for detailed caching documentation.

---

## Advanced Options

These options are for advanced users and debugging.

```bash
set -g @powerkit_debug "false"
set -g @powerkit_ui_backend "auto"
set -g @powerkit_segment_template ""
```

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_debug` | bool | `"false"` | Enable debug logging to `~/.cache/tmux-powerkit/powerkit.log` |
| `@powerkit_ui_backend` | enum | `"auto"` | Force UI backend: `auto`, `gum`, `fzf`, `basic` |
| `@powerkit_segment_template` | string | `""` | Override global segment template |

### UI Backend

PowerKit auto-detects available UI tools for interactive helpers:

| Value | Description |
|-------|-------------|
| `auto` | Auto-detect: gum → fzf → basic (default) |
| `gum` | Force [gum](https://github.com/charmbracelet/gum) |
| `fzf` | Force [fzf](https://github.com/junegunn/fzf) |
| `basic` | Use basic shell prompts (no dependencies) |

### Segment Template

Custom template for plugin segments. Variables available:

| Variable | Description |
|----------|-------------|
| `{icon}` | Plugin icon |
| `{content}` | Plugin text content |
| `{sep_left}` | Left separator |
| `{sep_right}` | Right separator |

Per-plugin templates: `@powerkit_plugin_<name>_template`

---

## Environment Variables

```bash
export POWERKIT_DEBUG=true              # Enable debug logging
export POWERKIT_ROOT=/path/to/powerkit  # Override installation path
```

| Variable | Description |
|----------|-------------|
| `POWERKIT_DEBUG` | Enable verbose debug logging |
| `POWERKIT_ROOT` | Override PowerKit installation directory |

---

## Option Types Reference

| Type | Description | Example |
|------|-------------|---------|
| `string` | Text value | `"value"` |
| `number` | Numeric value | `"30"` |
| `bool` | Boolean | `"true"` or `"false"` |
| `color` | Color name or hex | `"primary"` or `"#ff0000"` |
| `icon` | Nerd Font icon | `""` |
| `key` | Keybinding | `"C-e"` |
| `path` | File system path | `"/path/to/file"` |
| `enum` | Predefined values | `"warn"` |

---

## Complete Example

```bash
# ~/.tmux.conf

# Theme
set -g @powerkit_theme "catppuccin"
set -g @powerkit_theme_variant "mocha"
set -g @powerkit_transparent "false"

# Plugins
set -g @powerkit_plugins "git,kubernetes,cpu,memory,datetime"

# Separators
set -g @powerkit_separator_style "rounded"
set -g @powerkit_edge_separator_style "rounded"
set -g @powerkit_elements_spacing "false"

# Status bar
set -g @powerkit_status_interval "5"
set -g @powerkit_status_position "top"
set -g @powerkit_bar_layout "single"

# Window index icons
set -g @powerkit_window_index_icons "true"

# Session icons
set -g @powerkit_session_icon "auto"

# Keybindings
set -g @powerkit_show_options_key "C-e"
set -g @powerkit_theme_selector_key "C-r"
set -g @powerkit_keybinding_conflict_action "warn"

# Initialize PowerKit (keep this at the end)
run-shell ~/.tmux/plugins/tmux-powerkit/tmux-powerkit.tmux
```

---

## Related

- [Quick Start](Quick-Start) - Basic setup guide
- [Themes](Themes) - Theme configuration
- [Keybindings](Keybindings) - Keybinding reference
- [Helpers](Helpers) - Helper utilities
- [Architecture](Architecture) - System architecture
