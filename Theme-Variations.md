# Theme Variations

Tokyo Night offers four beautiful theme variations to match your preference and lighting conditions.

## Available Variations

### Night (Default)
The classic deep, dark theme - perfect for late-night coding sessions.

```bash
set -g @theme_variation 'night'
```

**Characteristics:**
- Deep dark background
- High contrast for extended use
- Vibrant accent colors
- Best for: Low-light environments, nighttime work

### Storm
A slightly lighter variation with softer contrasts.

```bash
set -g @theme_variation 'storm'
```

**Characteristics:**
- Medium-dark background
- Reduced eye strain with softer contrasts
- Muted accent colors
- Best for: Mixed lighting, all-day use

### Moon
A balanced theme with moderate brightness.

```bash
set -g @theme_variation 'moon'
```

**Characteristics:**
- Balanced darkness
- Comfortable for extended sessions
- Gentle on the eyes
- Best for: General use, mixed environments

### Day
A light theme for bright environments.

```bash
set -g @theme_variation 'day'
```

**Characteristics:**
- Light background
- Dark text for readability
- Inverted color scheme
- Best for: Bright rooms, daytime work, sunlight

## Switching Variations

To change the theme variation:

1. Edit your `~/.tmux.conf`:
   ```bash
   set -g @theme_variation 'storm'  # Change to your preferred variation
   ```

2. Reload tmux configuration:
   ```bash
   tmux source ~/.tmux.conf
   ```

The theme will update immediately.

## Color Palettes

Each variation uses carefully selected colors from the Tokyo Night color scheme:

| Element | Night | Storm | Moon | Day |
|---------|-------|-------|------|-----|
| Background | Deep Black | Dark Gray | Medium Dark | Light White |
| Foreground | Bright White | Light Gray | Soft White | Dark Black |
| Accents | Vibrant | Muted | Balanced | Inverted |
| Contrast | High | Medium | Medium | High |

## Customization

All variations support the same customization options:

```bash
# Works with any variation
set -g @theme_variation 'night'
set -g @theme_left_separator ''
set -g @theme_right_separator ''
set -g @theme_plugins 'datetime,weather,battery'
```

See [Custom Colors & Theming](Custom-Colors-Theming) for advanced color customization.

## Tips

- **Lighting matters**: Choose `day` for bright rooms, `night` for dark environments
- **Try them all**: Each variation has a unique feel, experiment to find your favorite
- **Consistency**: Use the same variation across all your terminal applications for a cohesive look
- **Switch as needed**: Feel free to change variations based on time of day or environment

## Related

- [Global Configuration](Global-Configuration) - Configure separators, icons, and layout
- [Custom Colors & Theming](Custom-Colors-Theming) - Override colors for any variation
- [Quick Start](Quick-Start) - Get started with your chosen variation
