# Custom Colors & Theming

Advanced color customization for Tokyo Night theme.

## Theme Variations

Tokyo Night offers four built-in variations. See [Theme Variations](Theme-Variations) for details.

```bash
set -g @theme_variation 'night'   # Default dark
set -g @theme_variation 'storm'   # Lighter dark
set -g @theme_variation 'moon'    # Balanced
set -g @theme_variation 'day'     # Light theme
```

## Plugin Colors

Each plugin supports accent color customization.

### Available Colors

All plugins accept these accent colors:

- `red`
- `green`
- `yellow`
- `blue`
- `magenta`
- `cyan` (default for most plugins)
- `white`

### Setting Plugin Colors

```bash
# Individual plugin colors
set -g @theme_plugin_datetime_accent_color 'cyan'
set -g @theme_plugin_battery_accent_color 'green'
set -g @theme_plugin_cpu_accent_color 'red'
set -g @theme_plugin_memory_accent_color 'yellow'
set -g @theme_plugin_git_accent_color 'magenta'
set -g @theme_plugin_docker_accent_color 'blue'
```

### Color Coding Strategy

Use colors meaningfully:

```bash
# System resources = warm colors (red, yellow, orange)
set -g @theme_plugin_cpu_accent_color 'red'
set -g @theme_plugin_memory_accent_color 'yellow'
set -g @theme_plugin_disk_accent_color 'red'

# Network = blue/cyan
set -g @theme_plugin_network_accent_color 'cyan'
set -g @theme_plugin_wifi_accent_color 'blue'
set -g @theme_plugin_vpn_accent_color 'blue'

# Development = magenta/purple
set -g @theme_plugin_git_accent_color 'magenta'
set -g @theme_plugin_docker_accent_color 'magenta'
set -g @theme_plugin_kubernetes_accent_color 'magenta'

# Info = green
set -g @theme_plugin_battery_accent_color 'green'
set -g @theme_plugin_datetime_accent_color 'green'
```

## Custom Icons

All plugins support custom icon configuration.

### Icon Configuration

```bash
# Datetime
set -g @theme_plugin_datetime_icon ' '

# Battery
set -g @theme_plugin_battery_icon '󰁹 '

# CPU
set -g @theme_plugin_cpu_icon ' '

# Memory
set -g @theme_plugin_memory_icon ' '

# Disk
set -g @theme_plugin_disk_icon ' '

# Network
set -g @theme_plugin_network_icon '󰛳 '

# WiFi
set -g @theme_plugin_wifi_icon '直 '

# VPN
set -g @theme_plugin_vpn_icon '嬨 '

# Bluetooth
set -g @theme_plugin_bluetooth_icon ' '

# Git
set -g @theme_plugin_git_icon ' '

# Docker
set -g @theme_plugin_docker_icon ' '

# Kubernetes
set -g @theme_plugin_kubernetes_icon '☸ '

# Weather
set -g @theme_plugin_weather_icon ' '
```

### Finding Icons

**Nerd Fonts Cheat Sheet**: https://www.nerdfonts.com/cheat-sheet

**Popular icon sets**:
- **Font Awesome**: , , , 
- **Material Design Icons**: 󰊤, 󰅀, 󰚌, 󰍉
- **Codicons**: , , , 
- **Devicons**: , , , 

### Emoji Icons

You can use emoji (though Nerd Font icons are recommended):

```bash
set -g @theme_plugin_battery_icon '🔋 '
set -g @theme_plugin_wifi_icon '📶 '
set -g @theme_plugin_git_icon '📁 '
set -g @theme_plugin_docker_icon '🐳 '
set -g @theme_plugin_weather_icon '☀️ '
```

## Separator Customization

### Powerline Separators

Classic Powerline style:

```bash
set -g @theme_left_separator ''
set -g @theme_right_separator ''
```

### Rounded Separators

Softer appearance:

```bash
set -g @theme_left_separator ''
set -g @theme_right_separator ''
```

### Arrow Separators

Simple arrows:

```bash
set -g @theme_left_separator ''
set -g @theme_right_separator ''
```

### Simple Separators

No special fonts required:

```bash
set -g @theme_left_separator '|'
set -g @theme_right_separator '|'
```

### No Separators

Clean minimal look:

```bash
set -g @theme_left_separator ''
set -g @theme_right_separator ''
```

### Mixed Separators

Different left and right:

```bash
set -g @theme_left_separator ''
set -g @theme_right_separator '|'
```

## Session Icon

### Auto-Detection (Recommended)

Automatically shows OS-appropriate icon:

```bash
set -g @theme_session_icon 'auto'
```

**Detected icons:**
- macOS: 
- Ubuntu: 
- Debian: 
- Arch: 
- Fedora: 
- CentOS: 
- Generic Linux: 

### Manual Icon

Override with specific icon:

```bash
set -g @theme_session_icon ' '     # Generic computer
set -g @theme_session_icon ' '     # Terminal
set -g @theme_session_icon ' '     # Window
set -g @theme_session_icon '󰒋 '     # Folder
set -g @theme_session_icon ' '     # Custom
```

## Advanced Customization

### Complete Example Configuration

A fully customized theme:

```bash
# Theme variation
set -g @theme_variation 'night'

# Status bar
set -g @theme_status_position 'bottom'
set -g @theme_status_justify 'left'

# Separators
set -g @theme_left_separator ''
set -g @theme_right_separator ''

# Session
set -g @theme_session_icon 'auto'

# Plugins
set -g @theme_plugins 'datetime,weather,battery,cpu,memory,git,docker'

# Custom colors (meaningful color coding)
set -g @theme_plugin_datetime_accent_color 'cyan'
set -g @theme_plugin_weather_accent_color 'blue'
set -g @theme_plugin_battery_accent_color 'green'
set -g @theme_plugin_cpu_accent_color 'red'
set -g @theme_plugin_memory_accent_color 'yellow'
set -g @theme_plugin_git_accent_color 'magenta'
set -g @theme_plugin_docker_accent_color 'blue'

# Custom icons
set -g @theme_plugin_datetime_icon '󰥔 '
set -g @theme_plugin_weather_icon ' '
set -g @theme_plugin_battery_icon ' '
set -g @theme_plugin_cpu_icon '󰻠 '
set -g @theme_plugin_memory_icon '󰍛 '
set -g @theme_plugin_git_icon ' '
set -g @theme_plugin_docker_icon ' '

# TPM
run '~/.tmux/plugins/tpm/tpm'
```

## Color Schemes by Use Case

### Developer Theme

Emphasize development tools:

```bash
set -g @theme_plugins 'datetime,git,docker,kubernetes,cpu,memory'
set -g @theme_plugin_git_accent_color 'magenta'      # Highlight git
set -g @theme_plugin_docker_accent_color 'blue'
set -g @theme_plugin_kubernetes_accent_color 'cyan'
```

### System Admin Theme

Focus on system metrics:

```bash
set -g @theme_plugins 'datetime,cpu,memory,disk,network,loadavg'
set -g @theme_plugin_cpu_accent_color 'red'          # Alert on CPU
set -g @theme_plugin_memory_accent_color 'yellow'    # Warn on memory
set -g @theme_plugin_disk_accent_color 'red'
set -g @theme_plugin_network_accent_color 'cyan'
```

### Laptop User Theme

Battery and connectivity focus:

```bash
set -g @theme_plugins 'datetime,battery,wifi,vpn,bluetooth'
set -g @theme_plugin_battery_accent_color 'green'    # Good = green
set -g @theme_plugin_wifi_accent_color 'blue'
set -g @theme_plugin_vpn_accent_color 'cyan'
set -g @theme_plugin_bluetooth_accent_color 'magenta'
```

### Minimalist Theme

Clean and simple:

```bash
set -g @theme_plugins 'datetime,battery'
set -g @theme_left_separator ''                      # No separators
set -g @theme_right_separator ''
set -g @theme_plugin_datetime_accent_color 'cyan'
set -g @theme_plugin_battery_accent_color 'cyan'     # Same color
```

## Tips

### Consistent Color Language

Choose a color scheme and stick with it:

**Semantic colors:**
- 🔴 Red: Alerts, high usage, critical
- 🟡 Yellow: Warnings, moderate usage
- 🟢 Green: OK, low usage, success
- 🔵 Blue: Info, network, connectivity
- 🟣 Magenta: Development, code
- 🔵 Cyan: Data, stats

**Example:**
```bash
# Critical resources = red
set -g @theme_plugin_cpu_accent_color 'red'
set -g @theme_plugin_disk_accent_color 'red'

# Warnings = yellow
set -g @theme_plugin_memory_accent_color 'yellow'

# Info = cyan
set -g @theme_plugin_datetime_accent_color 'cyan'
set -g @theme_plugin_network_accent_color 'cyan'
```

### Icon Consistency

Use icons from the same font family for visual harmony.

### Test Before Committing

Preview changes immediately:
```bash
tmux source ~/.tmux.conf
```

### Font Requirements

Ensure your terminal uses a Nerd Font for icon support.

## Related

- [Theme Variations](Theme-Variations) - Built-in color schemes
- [Global Configuration](Global-Configuration) - Layout and structure
- [Plugin System Overview](Plugin-System-Overview) - All plugins
- [Quick Start](Quick-Start) - Basic setup
