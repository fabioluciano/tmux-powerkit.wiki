# Packages Plugin

Monitor available package updates across different package managers in your status bar.

## Overview

The packages plugin is a unified package manager monitor that automatically detects your system's package manager and displays the number of available updates. It replaces the old separate plugins for Homebrew and yay, providing a single solution for package update monitoring across multiple Linux distributions and macOS.

**Multi-Platform**: Automatically detects and supports brew, yay, apt, dnf, pacman, and more.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `brew` | One of | Homebrew package manager (macOS/Linux) |
| `yay` | One of | AUR helper for Arch Linux |
| `apt` | One of | APT package manager (Debian/Ubuntu) |
| `dnf` | One of | DNF package manager (Fedora/RHEL) |
| `pacman` | One of | Pacman package manager (Arch Linux) |

**Note:** At least one package manager must be installed. The plugin auto-detects the available package manager in this order: brew → yay → dnf → apt → pacman.

## Features

- **Auto-Detection**: Automatically finds and uses your system's package manager
- **Multiple Backends**: Supports Homebrew, yay, APT, DNF, Pacman
- **Smart Caching**: Long cache TTL (30 minutes) for package update checks
- **Zero Configuration**: Works out-of-the-box on most systems
- **Backend Selection**: Option to force a specific package manager

## Supported Package Managers

### macOS
- **Homebrew**: `brew outdated`

### Linux
- **yay** (Arch Linux): AUR helper for Arch packages
- **APT** (Debian/Ubuntu): `apt list --upgradable`
- **DNF** (Fedora/RHEL): `dnf check-update`
- **Pacman** (Arch Linux): `pacman -Qu`

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_packages_icon` | `` | Icon for package display |
| `@powerkit_plugin_packages_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_packages_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_packages_backend` | `auto` | Preferred backend (`auto`, `brew`, `yay`, `apt`, `dnf`, `pacman`) |
| `@powerkit_plugin_packages_brew_options` | `--greedy` | Additional options for brew command |
| `@powerkit_plugin_packages_cache_ttl` | `3600` | Cache time in seconds (1 hour) |

## Smart Cache Invalidation

The plugin automatically invalidates its cache when you perform a system upgrade. This means that after running `pacman -Syu`, `apt upgrade`, `brew upgrade`, etc., the package count will update immediately instead of waiting for the cache TTL to expire.

**Monitored log files:**

| Package Manager | Log File |
|-----------------|----------|
| pacman/yay | `/var/log/pacman.log` |
| apt | `/var/log/dpkg.log` |
| dnf | `/var/log/dnf.log` |
| brew | `$(brew --prefix)/Cellar` directory mtime |

## Configuration Examples

### Basic Setup

```bash
set -g @powerkit_plugins 'packages'
```

### Force Specific Backend

```bash
# Force Homebrew even if other managers are present
set -g @powerkit_plugin_packages_backend 'brew'

# Force yay on Arch systems
set -g @powerkit_plugin_packages_backend 'yay'
```

### Custom Icon and Colors

```bash
# Custom package icon
set -g @powerkit_plugin_packages_icon '⬆️'

# Orange theme for updates
set -g @powerkit_plugin_packages_accent_color 'warning-strong'
```

### Brew-Specific Options

```bash
# Include cask updates for Homebrew
set -g @powerkit_plugin_packages_brew_options '--greedy'
```

### Faster Updates

```bash
# Check for updates every 10 minutes instead of 30
set -g @powerkit_plugin_packages_cache_ttl '600'
```

## Status Bar Display Examples

### Available Updates
```
📦 5        # 5 packages available for update
📦 23       # 23 packages available for update
```

### No Updates
```
📦 0        # All packages up to date
```

### Custom Icon
```
⬆️ 12       # 12 packages with custom icon
```

## Backend Detection Priority

The plugin uses the following detection order:

1. **yay** (if available and on Arch-based system)
2. **brew** (if available)
3. **apt** (if available and on Debian/Ubuntu)
4. **dnf** (if available and on Fedora/RHEL)
5. **pacman** (if available and on Arch-based system)

## System Requirements

### Homebrew (macOS/Linux)
```bash
# Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### yay (Arch Linux)
```bash
# Install yay
sudo pacman -S yay
```

### APT (Debian/Ubuntu)
- Pre-installed on Debian/Ubuntu systems

### DNF (Fedora/RHEL)
- Pre-installed on Fedora/RHEL systems

### Pacman (Arch Linux)
- Pre-installed on Arch Linux systems

## Troubleshooting

### No Package Count Shown

1. **Check package manager availability**:
   ```bash
   # Test each package manager
   which brew && brew outdated | wc -l
   which yay && yay -Qu | wc -l  
   which apt && apt list --upgradable 2>/dev/null | grep -c upgradable
   which dnf && dnf check-update -q | wc -l
   which pacman && pacman -Qu | wc -l
   ```

2. **Test plugin directly**:
   ```bash
   ~/.config/tmux/plugins/tmux-powerkit/src/plugin/packages.sh
   ```

3. **Force specific backend**:
   ```bash
   set -g @powerkit_plugin_packages_backend 'brew'
   ```

### Updates Not Detected

1. **Update package database**:
   ```bash
   # APT
   sudo apt update
   
   # DNF  
   sudo dnf check-update
   
   # Pacman
   sudo pacman -Sy
   
   # Homebrew
   brew update
   ```

2. **Check cache timing**:
   ```bash
   # Reduce cache TTL for faster updates
   set -g @powerkit_plugin_packages_cache_ttl '300'  # 5 minutes
   ```

### Wrong Package Manager Used

Force the correct backend:
```bash
# If you prefer yay over pacman on Arch
set -g @powerkit_plugin_packages_backend 'yay'

# If you want to use APT instead of other managers
set -g @powerkit_plugin_packages_backend 'apt'
```

## Advanced Usage

### Multiple Package Managers

If you have multiple package managers installed, you can create separate instances:

```bash
# Not directly supported, but you can force different backends
# in different tmux sessions or create custom scripts
```

### Integration with System Updates

The plugin shows available updates but doesn't perform them. For update integration:

```bash
# Create tmux keybindings for updates
bind U run-shell 'sudo apt upgrade -y'       # Ubuntu/Debian
bind U run-shell 'brew upgrade'              # Homebrew
bind U run-shell 'yay -Syu'                  # Arch with yay
```

### Conditional Display

Since updates are infrequent, you might want to hide when zero:
```bash
# This requires custom scripting - the plugin always shows count
# Consider using threshold-based display in future versions
```

## Performance Notes

- **Long Cache**: Default 30-minute cache prevents excessive package manager calls
- **Background Checking**: Package checks run in background to avoid blocking
- **Lock Prevention**: Built-in locking prevents multiple simultaneous checks

## Related Documentation

- [Plugin System Overview](Plugin-System-Overview.md)
- [Performance Caching](Performance-Caching.md)
- [Custom Colors Theming](Custom-Colors-Theming.md)