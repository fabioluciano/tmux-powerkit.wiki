# Quick Start

Get up and running with PowerKit in minutes!

## Minimal Configuration

Add this to your `~/.tmux.conf`:

```bash
# Enable TPM
set -g @plugin 'tmux-plugins/tpm'

# Install PowerKit
set -g @plugin 'fabioluciano/tmux-powerkit'

# Run TPM
run '~/.tmux/plugins/tpm/tpm'
```

Press `prefix + I` to install, then reload: `tmux source ~/.tmux.conf`

## Basic Customization

```bash
# Choose theme and variant
set -g @powerkit_theme 'tokyo-night'
set -g @powerkit_theme_variant 'night'

# Enable your favorite plugins (comma-separated)
set -g @powerkit_plugins 'datetime,weather,battery,cpu,memory,wifi'

# Set your location for weather
set -g @powerkit_plugin_weather_location 'New York'

# Auto-detect OS icon
set -g @powerkit_session_icon 'auto'

# Run TPM
run '~/.tmux/plugins/tpm/tpm'
```

## Available Themes

### Tokyo Night
```bash
set -g @powerkit_theme 'tokyo-night'
set -g @powerkit_theme_variant 'night'   # or: storm, moon, day
```

### Kiribyte
```bash
set -g @powerkit_theme 'kiribyte'
set -g @powerkit_theme_variant 'dark'
```

## Common Configurations

### Developer Setup
Perfect for software development with git and cloud integration:

```bash
set -g @powerkit_theme 'tokyo-night'
set -g @powerkit_theme_variant 'night'
set -g @powerkit_plugins 'datetime,git,cloud,kubernetes,cpu,memory,hostname'
```

### System Monitor
Focus on system metrics and performance:

```bash
set -g @powerkit_theme 'tokyo-night'
set -g @powerkit_theme_variant 'storm'
set -g @powerkit_plugins 'datetime,cpu,memory,disk,network,loadavg,temperature'
```

### Minimal Setup
Keep it simple with just the essentials:

```bash
set -g @powerkit_theme 'kiribyte'
set -g @powerkit_theme_variant 'dark'
set -g @powerkit_plugins 'datetime,battery,wifi'
```

### Power User
Enable all the features:

```bash
set -g @powerkit_theme 'tokyo-night'
set -g @powerkit_theme_variant 'night'
set -g @powerkit_plugins 'datetime,weather,battery,cpu,memory,disk,network,git,cloud,kubernetes,wifi,bluetooth,vpn,audiodevices,nowplaying,camera,smartkey'
```

## Interactive Helpers

The theme includes built-in interactive helpers:

| Keybinding | Description |
|------------|-------------|
| `prefix + Ctrl-e` | Options viewer - See all available options |
| `prefix + Ctrl-g` | Keybindings viewer - Browse all tmux keybindings |
| `prefix + Ctrl-i` | Audio input device selector |
| `prefix + Ctrl-s` | Audio output device selector |
| `prefix + Ctrl-q` | Kubernetes context selector |
| `prefix + Ctrl-w` | Kubernetes namespace selector |
| `prefix + Ctrl-x` | Clear all plugin caches |

## Transparent Mode

For a floating status bar look:

```bash
set -g @powerkit_transparent 'true'
```

## Custom Separators

### Separator Style

```bash
# Rounded/pill style (default)
set -g @powerkit_separator_style 'rounded'

# Normal powerline arrows
set -g @powerkit_separator_style 'normal'
```

### Separator Characters

```bash
# Powerline style (default)
set -g @powerkit_left_separator ''
set -g @powerkit_right_separator ''

# Rounded
set -g @powerkit_left_separator ''
set -g @powerkit_right_separator ''

# No separators
set -g @powerkit_left_separator ''
set -g @powerkit_right_separator ''
```

## Next Steps

- [Theme Variations](Theme-Variations) - Explore different color schemes
- [Global Configuration](Global-Configuration) - Customize status bar, separators, and icons
- [Plugin System Overview](Plugin-System-Overview) - Learn about all 36+ plugins
- [Interactive Keybindings](Interactive-Keybindings) - Discover interactive features

## Tips

1. **Start simple**: Begin with a few plugins and add more as needed
2. **Check performance**: Each plugin adds a small overhead
3. **Use cache wisely**: Adjust cache TTL for frequently updated plugins
4. **Explore keybindings**: Press `prefix + Ctrl-g` to discover all shortcuts
