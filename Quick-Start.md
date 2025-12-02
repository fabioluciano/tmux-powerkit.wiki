# Quick Start

Get up and running with Tokyo Night in minutes!

## Minimal Configuration

Add this to your `~/.tmux.conf`:

```bash
# Enable TPM
set -g @plugin 'tmux-plugins/tpm'

# Install Tokyo Night theme
set -g @plugin 'fabioluciano/tmux-tokyo-night'

# Run TPM
run '~/.tmux/plugins/tpm/tpm'
```

Press `prefix + I` to install, then reload: `tmux source ~/.tmux.conf`

## Basic Customization

```bash
# Choose theme variation (night, storm, moon, day)
set -g @theme_variation 'night'

# Enable your favorite plugins (comma-separated)
set -g @theme_plugins 'datetime,weather,battery,cpu,memory,wifi,camera'

# Set your location for weather
set -g @theme_plugin_weather_location 'New York'

# Auto-detect OS icon
set -g @theme_session_icon 'auto'

# Run TPM
run '~/.tmux/plugins/tpm/tpm'
```

## Common Configurations

### Developer Setup
Perfect for software development with git and cloud integration:

```bash
set -g @theme_variation 'night'
set -g @theme_plugins 'datetime,git,cloud,kubernetes,cpu,memory,hostname,camera'
```

### System Monitor
Focus on system metrics and performance:

```bash
set -g @theme_variation 'storm'
set -g @theme_plugins 'datetime,cpu,memory,disk,network,loadavg,temperature'
```

### Minimal Setup
Keep it simple with just the essentials:

```bash
set -g @theme_variation 'moon'
set -g @theme_plugins 'datetime,battery,wifi'
```

### Power User
Enable all the features:

```bash
set -g @theme_variation 'night'
set -g @theme_plugins 'datetime,weather,battery,cpu,memory,disk,network,git,cloud,kubernetes,wifi,bluetooth,vpn,audiodevices,nowplaying,camera'
```

## Interactive Helpers

The theme includes built-in interactive helpers:

| Keybinding | Description |
|------------|-------------|
| `prefix + ?` | Options viewer - See all available theme options |
| `prefix + B` | Keybindings viewer - Browse all tmux keybindings |
| `prefix + I` | Audio input device selector (if audiodevices plugin enabled) |
| `prefix + O` | Audio output device selector (if audiodevices plugin enabled) |
| `prefix + K` | Kubernetes context selector (if kubectl installed) |
| `prefix + N` | Kubernetes namespace selector (if kubectl installed) |

## Next Steps

- [Theme Variations](Theme-Variations) - Explore different color schemes
- [Global Configuration](Global-Configuration) - Customize status bar, separators, and icons
- [Plugin System Overview](Plugin-System-Overview) - Learn about available plugins
- [Interactive Keybindings](Interactive-Keybindings) - Discover interactive features

## Tips

1. **Start simple**: Begin with a few plugins and add more as needed
2. **Check performance**: Each plugin adds a small overhead, balance features with performance
3. **Use cache wisely**: Adjust cache TTL for plugins you use frequently
4. **Explore keybindings**: Press `prefix + B` to discover all available shortcuts
