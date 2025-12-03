# Plugin System Overview

Complete reference for all available plugins in Tokyo Night theme.

## Plugin Categories

### 📅 Time & Date
- **[Datetime](Datetime)** - Current date and time with customizable format

### 🌡️ System Monitoring
- **[Battery](Battery)** - Battery percentage and status
- **[Brightness](Brightness)** - Screen brightness level
- **[CPU](CPU)** - CPU usage percentage
- **[Disk](Disk)** - Disk space usage
- **[LoadAvg](LoadAvg)** - System load average (1m, 5m, 15m)
- **[Memory](Memory)** - RAM usage (used/total)
- **[Temperature](Temperature)** - CPU temperature (Linux only)
- **[Uptime](Uptime)** - System uptime

### 🌐 Network & Connectivity
- **[Network](Network)** - Network bandwidth (upload/download)
- **[WiFi](WiFi)** - WiFi SSID and signal strength
- **[VPN](VPN)** - VPN connection status
- **[External IP](External_IP)** - Public IP address
- **[Bluetooth](Bluetooth)** - Bluetooth status
- **[Weather](Weather)** - Current weather and temperature

### 💻 Development
- **[Cloud](Cloud)** - Cloud provider context (AWS/GCP/Azure)
- **[Git](Git)** - Git branch and status
- **[Kubernetes](Kubernetes)** - K8s context and namespace

### 🔐 Security
- **[SmartKey](SmartKey)** - Hardware security key interaction detection (YubiKey, SoloKeys, Nitrokey)

### 📦 Package Managers
- **[Packages](Packages)** - Unified package manager (brew, yay, apt, dnf, pacman)

### 🎵 Media & Audio  
- **[AudioDevices](AudioDevices)** - Audio device selector and status
- **[Camera](Camera)** - Privacy-focused camera activity monitor
- **[Microphone](Microphone)** - Microphone activity detection (Linux recommended)
- **[Now Playing](NowPlaying)** - Unified media player (Spotify, Music.app, playerctl, spt, osascript)
- **[Volume](Volume)** - System volume level

### 🖥️ System Info
- **[Hostname](Hostname)** - Current hostname

## Enabling Plugins

### Basic Configuration

Enable plugins with a comma-separated list:

```bash
set -g @theme_plugins 'datetime,battery,cpu,memory'
```

### Plugin Order

Plugins appear in the order you list them (left to right):

```bash
# datetime | battery | cpu | memory
set -g @theme_plugins 'datetime,battery,cpu,memory'

# cpu | memory | datetime | battery
set -g @theme_plugins 'cpu,memory,datetime,battery'
```

## Common Plugin Options

All plugins support these options:

### Icon

```bash
set -g @theme_plugin_<name>_icon '<icon>'
```

### Accent Color

```bash
set -g @theme_plugin_<name>_accent_color '<color>'
```

Available colors: `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`

### Cache TTL

```bash
set -g @theme_plugin_<name>_cache_ttl <seconds>
```

Higher values = less frequent updates, lower CPU usage.

## Conditional Plugins

Some plugins **automatically hide** when not applicable:

| Plugin | Hidden When |
|--------|-------------|
| **[Battery](Battery)** | No battery detected (desktop) |
| **[Bluetooth](Bluetooth)** | Bluetooth is off |
| **[Camera](Camera)** | Camera is inactive (default) or macOS |
| **[Microphone](Microphone)** | Microphone is inactive (default) or macOS |
| **[Temperature](Temperature)** | macOS (not supported) |
| **[VPN](VPN)** | VPN disconnected |
| **[WiFi](WiFi)** | WiFi disconnected |
| **[External IP](External_IP)** | No internet connection |
| **[Git](Git)** | Not in a Git repository |

This keeps your status bar clean and relevant.

## Plugin Reference

### Quick Reference Table

| Plugin | Default Icon | Default Cache | Platform | Requires Internet |
|--------|-------------|---------------|----------|-------------------|
| AudioDevices | 🎧 | 8s | All | ❌ |
| Battery | 󰁹 | 45s | All | ❌ |
| Bluetooth |  | 20s | All | ❌ |
| Brightness | ☀ | 4s | All | ❌ |
| Camera | 📷 | 5s | Linux only | ❌ |
| Cloud | ☁ | 60s | All | ❌ |
| CPU |  | 3s | All | ❌ |
| Datetime |  | N/A | All | ❌ |
| Disk |  | 120s | All | ❌ |
| External IP | 🌐 | 300s | All | ✅ |
| Git |  | 5s | All | ❌ |
| Hostname | 󰒋 | N/A | All | ❌ |
| Kubernetes | ☸ | 45s | All | ❌ |
| LoadAvg | 󰾆 | 8s | All | ❌ |
| Memory |  | 5s | All | ❌ |
| Microphone | 🎤 | 2s | Linux only | ❌ |
| Network | 󰛳 | 4s | All | ❌ |
| NowPlaying |  | 5s | All | ❌ |
| Packages |  | 3600s | All | ❌ |
| Temperature | 🌡 | 10s | Linux only | ❌ |
| Uptime | 󰅐 | 300s | All | ❌ |
| VPN | 嬨 | 15s | All | ❌ |
| Volume | 墳 | 3s | All | ❌ |
| Weather |  | 900s | All | ✅ |
| WiFi | 直 | 15s | All | ❌ |

## Example Configurations

### Developer Setup
```bash
set -g @theme_plugins 'datetime,git,kubernetes,cpu,memory'
```

### System Administrator
```bash
set -g @theme_plugins 'datetime,cpu,memory,disk,network,loadavg,hostname'
```

### Laptop User
```bash
set -g @theme_plugins 'datetime,battery,wifi,bluetooth,volume'
```

### DevOps Engineer
```bash
set -g @theme_plugins 'kubernetes,git,hostname,cpu,memory'
```

### Minimalist
```bash
set -g @theme_plugins 'datetime,battery'
```

### Power User
```bash
set -g @theme_plugins 'datetime,weather,battery,cpu,memory,disk,network,wifi,vpn,git,kubernetes,spotify'
```

## Performance Considerations

### Cache TTL Guidelines

| Update Need | Recommended TTL | Example Plugins |
|-------------|-----------------|-----------------|
| Real-time | 1-2s | CPU, Memory, Network |
| Frequent | 2-5s | Git, WiFi |
| Moderate | 5-10s | Battery, Disk, VPN |
| Infrequent | 60-300s | Uptime, External IP |
| Very slow | 900-3600s | Weather, Homebrew, Yay |

### Optimization Tips

1. **Start minimal**: Add plugins gradually
2. **Increase cache**: Higher TTL = lower CPU usage
3. **Remove unused**: Disable plugins you don't need
4. **Monitor impact**: Check tmux CPU usage with many plugins

## Plugin Development

Want to create your own plugin? Check the existing plugin files in `src/plugin/` for examples.

## Related

- [Quick Start](Quick-Start) - Get started with basic plugins
- [Global Configuration](Global-Configuration) - Configure status bar layout
- [Performance & Caching](Performance-Caching) - Optimize plugin performance
- [Custom Colors & Theming](Custom-Colors-Theming) - Customize plugin appearance
