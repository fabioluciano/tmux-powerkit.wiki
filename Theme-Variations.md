# Theme Variations

PowerKit supports 9 themes with multiple variants, allowing you to match your terminal aesthetic.

## Available Themes

### Tokyo Night

The classic Tokyo Night color scheme, inspired by the VS Code theme.

| Variant | Description | Background |
|---------|-------------|------------|
| `night` | Deep dark theme (default) | `#1a1b26` |

```bash
set -g @powerkit_theme 'tokyo-night'
set -g @powerkit_theme_variant 'night'
```

### Catppuccin

A soothing pastel theme for the high-spirited. Comes in 4 delicious flavors.

| Variant | Description | Background |
|---------|-------------|------------|
| `mocha` | Darkest variant | `#1e1e2e` |
| `macchiato` | Medium-dark variant | `#24273a` |
| `frappe` | Lighter dark variant | `#303446` |
| `latte` | Light variant | `#eff1f5` |

```bash
set -g @powerkit_theme 'catppuccin'
set -g @powerkit_theme_variant 'mocha'
```

### Dracula

A dark theme with vibrant colors inspired by the classic Dracula palette.

| Variant | Description | Background |
|---------|-------------|------------|
| `dark` | Classic Dracula dark | `#282a36` |

```bash
set -g @powerkit_theme 'dracula'
set -g @powerkit_theme_variant 'dark'
```

### Gruvbox

A retro groove color scheme inspired by the classic vim colorscheme.

| Variant | Description | Background |
|---------|-------------|------------|
| `dark` | Dark mode | `#282828` |
| `light` | Light mode | `#fbf1c7` |

```bash
set -g @powerkit_theme 'gruvbox'
set -g @powerkit_theme_variant 'dark'
```

### Kiribyte

A pastel-inspired dark theme with softer colors.

| Variant | Description | Background |
|---------|-------------|------------|
| `dark` | Pastel dark theme | `#2a2b3d` |

```bash
set -g @powerkit_theme 'kiribyte'
set -g @powerkit_theme_variant 'dark'
```

### Nord

An arctic, north-bluish color palette inspired by the beauty of the Nordic landscapes.

| Variant | Description | Background |
|---------|-------------|------------|
| `dark` | Polar night | `#2e3440` |

```bash
set -g @powerkit_theme 'nord'
set -g @powerkit_theme_variant 'dark'
```

### One Dark

A dark theme inspired by Atom's One Dark syntax theme.

| Variant | Description | Background |
|---------|-------------|------------|
| `dark` | Classic One Dark | `#282c34` |

```bash
set -g @powerkit_theme 'onedark'
set -g @powerkit_theme_variant 'dark'
```

### Rosé Pine

All natural pine, faux fur and a bit of soho vibes for the classy minimalist.

| Variant | Description | Background |
|---------|-------------|------------|
| `main` | Dark rose-tinted | `#191724` |
| `moon` | Slightly lighter | `#232136` |
| `dawn` | Light variant | `#faf4ed` |

```bash
set -g @powerkit_theme 'rose-pine'
set -g @powerkit_theme_variant 'main'
```

### Solarized

Precision colors for machines and people, designed with both readability and reproduction in mind.

| Variant | Description | Background |
|---------|-------------|------------|
| `dark` | Dark mode | `#002b36` |
| `light` | Light mode | `#fdf6e3` |

```bash
set -g @powerkit_theme 'solarized'
set -g @powerkit_theme_variant 'dark'
```

## Configuration

### Setting Theme and Variant

```bash
# Theme family
set -g @powerkit_theme 'tokyo-night'

# Theme variant (optional - auto-detects first available if not set)
set -g @powerkit_theme_variant 'night'
```

### Theme Selector Keybinding

You can switch themes interactively using the theme selector:

```bash
# Default: prefix + Ctrl+r
set -g @powerkit_theme_selector_key 'C-r'
```

### Auto-detection

If you only set `@powerkit_theme`, PowerKit will automatically use the first available variant:

```bash
# Will use 'night' variant automatically
set -g @powerkit_theme 'tokyo-night'

# Will use 'mocha' variant automatically
set -g @powerkit_theme 'catppuccin'

# Will use 'dark' variant automatically
set -g @powerkit_theme 'dracula'
```

## Semantic Colors

All themes define the same semantic color names, allowing plugins to work consistently across themes:

### Core Colors
| Name | Description |
|------|-------------|
| `background` | Main background |
| `surface` | Surface/card background |
| `overlay` | Overlay/modal background |
| `text` | Primary text |
| `text-muted` | Secondary/muted text |
| `border` | Default border |

### Semantic Colors
| Name | Description |
|------|-------------|
| `primary` | Primary brand color |
| `secondary` | Secondary color |
| `accent` | Accent/highlight color |

### Status Colors
| Name | Description |
|------|-------------|
| `success` | Success state (green) |
| `warning` | Warning state (yellow/orange) |
| `error` | Error state (red) |
| `info` | Informational state (blue) |

### Interactive Colors
| Name | Description |
|------|-------------|
| `active` | Active/selected state |
| `disabled` | Disabled state |
| `hover` | Hover state |
| `focus` | Focus state |

### Subtle Variants
| Name | Description |
|------|-------------|
| `success-subtle` | Softer success color |
| `warning-subtle` | Softer warning color |
| `error-subtle` | Softer error color |
| `info-subtle` | Softer info color |

## Theme Comparison

### Dark Themes at a Glance

| Theme | Background | Primary | Accent | Character |
|-------|------------|---------|--------|-----------|
| Tokyo Night | `#1a1b26` | Blue | Purple | Vibrant |
| Catppuccin Mocha | `#1e1e2e` | Blue | Mauve | Pastel |
| Dracula | `#282a36` | Purple | Pink | Bold |
| Gruvbox Dark | `#282828` | Yellow | Orange | Warm |
| Kiribyte | `#2a2b3d` | Purple | Pink | Soft |
| Nord | `#2e3440` | Blue | Cyan | Cool |
| One Dark | `#282c34` | Blue | Purple | Balanced |
| Rosé Pine | `#191724` | Rose | Gold | Elegant |
| Solarized Dark | `#002b36` | Blue | Orange | Scientific |

### Light Themes at a Glance

| Theme | Background | Primary | Best For |
|-------|------------|---------|----------|
| Catppuccin Latte | `#eff1f5` | Blue | Bright environments |
| Gruvbox Light | `#fbf1c7` | Yellow | Warm daylight |
| Rosé Pine Dawn | `#faf4ed` | Rose | Subtle elegance |
| Solarized Light | `#fdf6e3` | Blue | High readability |

## Creating Custom Themes

You can create your own theme by adding files to `src/themes/<theme_name>/<variant>.sh`:

```bash
#!/usr/bin/env bash
# My Custom Theme

declare -A THEME_COLORS=(
    # Backgrounds
    [background]="#1e1e2e"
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

    # Semantic
    [primary]="#89b4fa"
    [secondary]="#74c7ec"
    [accent]="#cba6f7"

    # Status
    [success]="#a6e3a1"
    [warning]="#f9e2af"
    [error]="#f38ba8"
    [info]="#89dceb"

    # Interactive
    [active]="#89b4fa"
    [disabled]="#6c7086"
    [hover]="#313244"
    [focus]="#89dceb"

    # Subtle variants
    [success-subtle]="#94e2d5"
    [warning-subtle]="#fab387"
    [error-subtle]="#eba0ac"
    [info-subtle]="#74c7ec"

    # System
    [white]="#ffffff"
    [black]="#000000"
    [transparent]="NONE"
    [none]="NONE"
)

export THEME_COLORS
```

## Tips

1. **Test in different lighting**: Some themes look better in different environments
2. **Consider contrast**: Ensure text is readable against backgrounds
3. **Match your terminal**: Choose a theme that complements your terminal colors
4. **Try transparent mode**: Some themes look great with `@powerkit_transparent 'true'`
5. **Use theme selector**: Press `prefix + Ctrl+r` to quickly switch between themes
