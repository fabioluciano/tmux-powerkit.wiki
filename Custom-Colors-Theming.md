# Custom Colors & Theming

PowerKit uses a semantic color system that allows consistent theming across all plugins.

## Semantic Color System

Instead of hardcoding hex colors, PowerKit uses semantic color names that are resolved by the active theme.

### How It Works

1. You configure plugins with semantic names:
   ```bash
   set -g @powerkit_plugin_cpu_accent_color 'warning'
   ```

2. The theme defines what `warning` means:
   ```bash
   # Tokyo Night
   THEME_COLORS[warning]="#e0af68"
   
   # Kiribyte
   THEME_COLORS[warning]="#e0c49a"
   ```

3. PowerKit resolves the color at runtime based on the active theme.

**Benefits:**
- Switch themes without reconfiguring plugins
- Consistent colors across all plugins
- Meaningful, memorable color names

## Available Semantic Colors

### Core Colors

| Name | Description | Typical Use |
|------|-------------|-------------|
| `background` | Main background | Status bar background |
| `background-alt` | Alternative background | Secondary areas |
| `surface` | Surface/card background | Plugin backgrounds |
| `overlay` | Overlay/modal background | Popups |

### Text Colors

| Name | Description | Typical Use |
|------|-------------|-------------|
| `text` | Primary text | Main content |
| `text-muted` | Secondary text | Less important info |
| `text-disabled` | Disabled text | Inactive items |
| `white` | Pure white | High contrast text |
| `black` | Pure black | High contrast backgrounds |

### Border Colors

| Name | Description | Typical Use |
|------|-------------|-------------|
| `border` | Default border | Standard borders |
| `border-subtle` | Subtle border | Inactive items |
| `border-strong` | Strong border | Active items |

### Brand Colors

| Name | Description | Typical Use |
|------|-------------|-------------|
| `primary` | Primary brand | Main highlights |
| `secondary` | Secondary color | Default plugin content |
| `accent` | Accent color | Special highlights |

### Status Colors

| Name | Description | Typical Use |
|------|-------------|-------------|
| `success` | Success state | Good values, connected |
| `warning` | Warning state | Warning thresholds |
| `error` | Error state | Critical thresholds, errors |
| `info` | Informational | Neutral information |

### Status Variants

| Name | Description | Typical Use |
|------|-------------|-------------|
| `success-subtle` | Subtle success | Secondary success indicators |
| `warning-strong` | Strong warning | Urgent warnings |
| `error-strong` | Strong error | Critical errors |
| `info-subtle` | Subtle info | Secondary information |

### Interactive States

| Name | Description | Typical Use |
|------|-------------|-------------|
| `active` | Active state | Selected items, icons |
| `disabled` | Disabled state | Inactive items |
| `hover` | Hover state | Mouse over |
| `focus` | Focus state | Keyboard focus |

### Special Values

| Name | Description |
|------|-------------|
| `transparent` | Transparent (NONE) |
| `none` | No color (NONE) |

## Configuring Plugin Colors

### Basic Configuration

```bash
# Content background color
set -g @powerkit_plugin_cpu_accent_color 'secondary'

# Icon background color
set -g @powerkit_plugin_cpu_accent_color_icon 'active'
```

### Threshold Colors

For plugins with thresholds (cpu, memory, disk, etc.):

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

### State-Based Colors

For plugins with states (bluetooth, vpn, etc.):

```bash
# Normal state
set -g @powerkit_plugin_bluetooth_accent_color 'secondary'
set -g @powerkit_plugin_bluetooth_accent_color_icon 'active'

# Connected state
set -g @powerkit_plugin_bluetooth_connected_accent_color 'secondary'
set -g @powerkit_plugin_bluetooth_connected_accent_color_icon 'success'

# Disconnected state
set -g @powerkit_plugin_bluetooth_off_accent_color 'disabled'
set -g @powerkit_plugin_bluetooth_off_accent_color_icon 'disabled'
```

## Using Hex Colors

You can also use hex colors directly:

```bash
set -g @powerkit_plugin_cpu_accent_color '#ff0000'
set -g @powerkit_plugin_cpu_accent_color_icon '#cc0000'
```

**Note:** Hex colors won't change when switching themes.

## Default Color Scheme

PowerKit uses these defaults for all plugins:

| Purpose | Color | Icon Color |
|---------|-------|------------|
| Normal | `secondary` | `active` |
| Warning | `warning` | `warning-strong` |
| Critical | `error` | `error-strong` |

## Window Colors

### Active Window

```bash
# Number/index background
set -g @powerkit_active_window_number_bg 'accent'

# Content background
set -g @powerkit_active_window_content_bg 'primary'
```

### Inactive Window

```bash
# Number/index background
set -g @powerkit_inactive_window_number_bg 'border-subtle'

# Content background
set -g @powerkit_inactive_window_content_bg 'border'
```

## Pane Border Colors

```bash
# Active pane border
set -g @powerkit_active_pane_border_style 'border-strong'

# Inactive pane border
set -g @powerkit_inactive_pane_border_style 'surface'
```

## Creating Custom Themes

Create a new theme file in `src/themes/<theme>/<variant>.sh`:

```bash
#!/usr/bin/env bash
# My Custom Theme

declare -A THEME_COLORS=(
    # Transparent
    [transparent]="NONE"
    [none]="NONE"
    
    # Backgrounds
    [background]="#1e1e2e"
    [background-alt]="#181825"
    [surface]="#313244"
    [overlay]="#45475a"
    
    # Text
    [text]="#cdd6f4"
    [text-muted]="#a6adc8"
    [text-disabled]="#6c7086"
    
    # Borders
    [border]="#45475a"
    [border-subtle]="#313244"
    [border-strong]="#585b70"
    
    # Brand
    [primary]="#89b4fa"
    [secondary]="#74c7ec"
    [accent]="#cba6f7"
    
    # Status
    [success]="#a6e3a1"
    [warning]="#f9e2af"
    [error]="#f38ba8"
    [info]="#89dceb"
    
    # Status Variants
    [success-subtle]="#94e2d5"
    [warning-strong]="#fab387"
    [error-strong]="#eba0ac"
    [info-subtle]="#74c7ec"
    
    # Interactive
    [active]="#89b4fa"
    [disabled]="#6c7086"
    [hover]="#313244"
    [focus]="#89dceb"
    
    # System
    [white]="#ffffff"
    [black]="#000000"
)

export THEME_COLORS
```

Then use it:

```bash
set -g @powerkit_theme 'my-custom-theme'
set -g @powerkit_theme_variant 'default'
```

## Tips

1. **Use semantic colors**: They adapt to theme changes
2. **Be consistent**: Use the same colors for similar states
3. **Test contrast**: Ensure text is readable
4. **Consider colorblind users**: Don't rely on color alone

## Example Configuration

```bash
# Theme
set -g @powerkit_theme 'tokyo-night'
set -g @powerkit_theme_variant 'night'

# CPU with custom warning colors
set -g @powerkit_plugin_cpu_accent_color 'secondary'
set -g @powerkit_plugin_cpu_warning_accent_color 'warning'
set -g @powerkit_plugin_cpu_critical_accent_color 'error'

# Git with modified indicator
set -g @powerkit_plugin_git_accent_color 'secondary'
set -g @powerkit_plugin_git_modified_accent_color 'warning'

# Battery with low battery warning
set -g @powerkit_plugin_battery_accent_color 'secondary'
set -g @powerkit_plugin_battery_warning_accent_color 'warning'
set -g @powerkit_plugin_battery_low_accent_color 'error'

# Window colors
set -g @powerkit_active_window_number_bg 'accent'
set -g @powerkit_active_window_content_bg 'primary'
set -g @powerkit_inactive_window_number_bg 'border-subtle'
```
