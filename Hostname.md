# Hostname Plugin

Display the current system hostname in your status bar.

## Overview

The hostname plugin displays your system's hostname, useful for identifying which machine you're working on, especially in multi-server environments or when using SSH connections. It provides options for displaying either the short hostname or the fully qualified domain name (FQDN).

**🔄 Universal**: Works on all Unix-like systems without external dependencies.

## Features

- **Format Options**: Choose between short hostname or FQDN
- **No Dependencies**: Uses built-in system commands
- **Lightweight**: Minimal resource usage
- **Static Content**: Hostname rarely changes, so minimal cache needed

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@theme_plugin_hostname_icon` | `🖥️` | Icon for hostname display |
| `@theme_plugin_hostname_accent_color` | `cyan` | Default accent color |
| `@theme_plugin_hostname_accent_color_icon` | `cyan1` | Default icon accent color |
| `@theme_plugin_hostname_format` | `short` | Display format (`short` or `full`) |

## Configuration Examples

### Basic Setup

```bash
set -g @theme_plugins 'hostname'
```

### Full Hostname (FQDN)

```bash
# Show fully qualified domain name
set -g @theme_plugin_hostname_format 'full'
```

### Custom Icon

```bash
# Use different icon
set -g @theme_plugin_hostname_icon '💻'

# Or use text
set -g @theme_plugin_hostname_icon 'HOST'
```

### Custom Colors

```bash
# Use blue theme
set -g @theme_plugin_hostname_accent_color 'blue'
set -g @theme_plugin_hostname_accent_color_icon 'blue1'
```

## Status Bar Display Examples

### Short Hostname (Default)
```
🖥️ myserver
```

### Full Hostname
```
🖥️ myserver.example.com
```

### Custom Icon
```
💻 workstation
HOST myserver
```

## Format Options

| Format | Command Used | Example Output |
|--------|--------------|----------------|
| `short` | `hostname -s` | `myserver` |
| `full` | `hostname -f` | `myserver.example.com` |

## Use Cases

### Development Environments
Perfect for distinguishing between different development machines:
```bash
# Different colors for different environments
set -g @theme_plugin_hostname_accent_color 'green'  # Production
# or
set -g @theme_plugin_hostname_accent_color 'yellow' # Staging
# or  
set -g @theme_plugin_hostname_accent_color 'blue'   # Development
```

### SSH Sessions
Helps identify which remote server you're connected to:
```bash
# Show full domain to identify environment
set -g @theme_plugin_hostname_format 'full'
```

### Container Environments
Useful in Docker/Kubernetes environments where hostnames are auto-generated:
```bash
# Keep it short in containers
set -g @theme_plugin_hostname_format 'short'
```

## System Requirements

### All Systems
- **hostname command**: Available on all Unix-like systems
- **No external dependencies**: Uses built-in commands only

## Troubleshooting

### No Hostname Shown

1. **Test hostname command**:
   ```bash
   # Test short hostname
   hostname -s
   
   # Test full hostname  
   hostname -f
   
   # Fallback
   hostname
   ```

2. **Check plugin directly**:
   ```bash
   ~/.config/tmux/plugins/tmux-tokyo-night/src/plugin/hostname.sh
   ```

### Hostname Too Long

Use short format to reduce length:
```bash
set -g @theme_plugin_hostname_format 'short'
```

### Wrong Hostname Displayed

1. **Check system hostname**:
   ```bash
   # View current hostname
   hostname
   hostnamectl status  # On systemd systems
   ```

2. **Update hostname if needed**:
   ```bash
   # Temporary change
   sudo hostname newname
   
   # Permanent change (varies by system)
   sudo hostnamectl set-hostname newname  # systemd
   echo 'newname' | sudo tee /etc/hostname  # traditional
   ```

## Advanced Usage

### Dynamic Hostname Colors

You can create different tmux configurations for different environments:

```bash
# In ~/.tmux.conf.production
set -g @theme_plugin_hostname_accent_color 'red'
set -g @theme_plugin_hostname_icon '🔴'

# In ~/.tmux.conf.development  
set -g @theme_plugin_hostname_accent_color 'green'
set -g @theme_plugin_hostname_icon '🟢'
```

### Combined with Other Plugins

Hostname works well with other system information plugins:
```bash
set -g @theme_plugins 'hostname,datetime,uptime,git'
```

### SSH Integration

For SSH sessions, you might want to emphasize the hostname:
```bash
# Make hostname more prominent in SSH sessions
set -g @theme_plugin_hostname_format 'full'
set -g @theme_plugin_hostname_accent_color 'yellow'
```

## Related Documentation

- [Uptime](Uptime.md) - System uptime information
- [Plugin System Overview](Plugin-System-Overview.md)
- [Custom Colors Theming](Custom-Colors-Theming.md)