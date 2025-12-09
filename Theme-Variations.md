# Theme Variations

PowerKit supports multiple themes, each with their own color variations.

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

### Kiribyte

A pastel-inspired dark theme with softer colors.

| Variant | Description | Background |
|---------|-------------|------------|
| `dark` | Pastel dark theme | `#2a2b3d` |

```bash
set -g @powerkit_theme 'kiribyte'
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

### Auto-detection

If you only set `@powerkit_theme`, PowerKit will automatically use the first available variant:

```bash
# Will use 'night' variant automatically
set -g @powerkit_theme 'tokyo-night'

# Will use 'dark' variant automatically  
set -g @powerkit_theme 'kiribyte'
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

## Theme Comparison

### Tokyo Night Night vs Kiribyte Dark

| Color | Tokyo Night Night | Kiribyte Dark |
|-------|-------------------|---------------|
| Background | `#1a1b26` (deep blue-black) | `#2a2b3d` (soft purple-black) |
| Primary | `#7aa2f7` (bright blue) | `#b8a3e8` (soft purple) |
| Secondary | `#394b70` (muted blue) | `#687aa3` (blue-gray) |
| Success | `#9ece6a` (lime green) | `#c7e8a8` (mint green) |
| Warning | `#e0af68` (amber) | `#e0c49a` (beige) |
| Error | `#f7768e` (coral red) | `#ff6b85` (rose) |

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
    
    # Variants
    [success-subtle]="#94e2d5"
    [warning-strong]="#fab387"
    [error-strong]="#eba0ac"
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
