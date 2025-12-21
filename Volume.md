# Volume Plugin

Monitor system volume level with visual indicators for different volume ranges and mute state.

## Overview

The volume plugin displays your system's current volume percentage with dynamic icons that change based on volume level and mute status. It provides visual feedback for audio levels and automatically detects the appropriate audio system on your platform.

**🔄 Cross-Platform**: Works seamlessly with PulseAudio/PipeWire (Linux) and Core Audio (macOS).

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `pactl`, `wpctl`, or `amixer` (Linux) | At least one (Linux) | Audio control utility (PulseAudio, PipeWire, or ALSA) |
| `osascript` (macOS) | Yes (macOS) | AppleScript command-line tool (built-in on macOS) |

## Features

- **Dynamic Icons**: Different icons for low, medium, high, and muted volume
- **Threshold-Based**: Configurable thresholds for volume level indicators
- **Mute Detection**: Special icon and color for muted state
- **Fast Updates**: Optimized caching for responsive volume changes
- **Cross-Platform**: Automatic detection of audio backend

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_volume_icon` | `󰕾` | Default volume icon |
| `@powerkit_plugin_volume_icon_muted` | `` | Icon when muted |
| `@powerkit_plugin_volume_icon_low` | `󰕿` | Icon for low volume |
| `@powerkit_plugin_volume_icon_medium` | `󰖀` | Icon for medium volume |
| `@powerkit_plugin_volume_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_volume_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_volume_muted_accent_color` | `error` | Color when muted |
| `@powerkit_plugin_volume_muted_accent_color_icon` | `error-strong` | Icon color when muted |
| `@powerkit_plugin_volume_cache_ttl` | `3` | Cache time in seconds |
| `@powerkit_plugin_volume_low_threshold` | `30` | Below this = low icon (%) |
| `@powerkit_plugin_volume_medium_threshold` | `70` | Below this = medium icon (%) |

## Configuration Examples

### Basic Setup

```bash
set -g @powerkit_plugins 'volume'
```

### Custom Icons

```bash
# Use emoji icons
set -g @powerkit_plugin_volume_icon '🔊'
set -g @powerkit_plugin_volume_icon_muted '🔇'
set -g @powerkit_plugin_volume_icon_low '🔈'
set -g @powerkit_plugin_volume_icon_medium '🔉'
```

### Custom Thresholds

```bash
# More sensitive thresholds
set -g @powerkit_plugin_volume_low_threshold '20'
set -g @powerkit_plugin_volume_medium_threshold '60'
```

### Custom Colors

```bash
# Green for normal, red for muted
set -g @powerkit_plugin_volume_accent_color 'success'
set -g @powerkit_plugin_volume_muted_accent_color 'error'
```

### Fast Updates

```bash
# Update every second for real-time feedback
set -g @powerkit_plugin_volume_cache_ttl '1'
```

## Status Bar Display Examples

### Normal Volume Levels
```
󰕿 25%    # Low volume (below 30%)
󰖀 55%    # Medium volume (30-70%)
󰕾 85%    # High volume (above 70%)
```

### Muted State
```
󰖁 0%     # Muted (special color)
```

### Custom Icons
```
🔈 25%    # Low volume with emoji
🔉 55%    # Medium volume with emoji
🔊 85%    # High volume with emoji
🔇 0%     # Muted with emoji
```

## Volume Thresholds

The plugin uses configurable thresholds to determine which icon to display:

| Volume Range | Default Icon | Threshold Setting |
|--------------|--------------|-------------------|
| 0% (Muted) | `󰖁` | Always when muted |
| 1-30% | `󰕿` | `@powerkit_plugin_volume_low_threshold` |
| 31-70% | `󰖀` | `@powerkit_plugin_volume_medium_threshold` |
| 71-100% | `󰕾` | Above medium threshold |

## System Requirements

### Linux
- **PulseAudio**: `pactl` command (usually pre-installed)
- **PipeWire**: `pactl` or `pamixer` command
- **ALSA**: `amixer` command (fallback)

### macOS
- **Core Audio**: `osascript` (built-in)

## Installation Dependencies

Most systems have the required tools pre-installed. If needed:

```bash
# Ubuntu/Debian
sudo apt install pulseaudio-utils

# Arch Linux
sudo pacman -S pulseaudio-alsa

# Fedora
sudo dnf install pulseaudio-utils

# macOS
# No additional packages needed
```

## Troubleshooting

### No Volume Information Shown

1. **Check audio system**:
   ```bash
   # Linux - PulseAudio
   pactl info
   
   # Linux - Alternative tools
   pamixer --get-volume
   amixer get Master
   
   # macOS
   osascript -e 'get volume settings'
   ```

2. **Test plugin directly**:
   ```bash
   ~/.config/tmux/plugins/tmux-powerkit/src/plugin/volume.sh
   ```

### Wrong Volume Displayed

1. **Check default audio device**:
   ```bash
   # Linux
   pactl list short sinks
   pactl info | grep "Default Sink"
   ```

2. **Verify audio tools**:
   ```bash
   # Test volume commands
   pactl get-sink-volume @DEFAULT_SINK@
   pamixer --get-volume
   ```

### Volume Updates Too Slow

Reduce cache TTL for faster updates:
```bash
set -g @powerkit_plugin_volume_cache_ttl '1'
```

### Icons Not Displaying

Make sure your terminal supports the required font icons or use emoji alternatives:
```bash
# Use emoji instead of Nerd Font icons
set -g @powerkit_plugin_volume_icon '🔊'
set -g @powerkit_plugin_volume_icon_muted '🔇'
```

## Advanced Usage

### Integration with Volume Controls

The plugin displays volume but doesn't control it. For volume control integration:

```bash
# Linux - PulseAudio/PipeWire
pactl set-sink-volume @DEFAULT_SINK@ +5%
pactl set-sink-volume @DEFAULT_SINK@ -5%
pactl set-sink-mute @DEFAULT_SINK@ toggle

# macOS
osascript -e 'set volume output volume (output volume of (get volume settings) + 10)'
osascript -e 'set volume output muted (not (output muted of (get volume settings)))'
```

### Custom Volume Keybindings

Add tmux keybindings for volume control:
```bash
# Add to tmux.conf
bind-key + run-shell 'pactl set-sink-volume @DEFAULT_SINK@ +5%'
bind-key - run-shell 'pactl set-sink-volume @DEFAULT_SINK@ -5%'
bind-key m run-shell 'pactl set-sink-mute @DEFAULT_SINK@ toggle'
```

## Related Documentation

- [AudioDevices](AudioDevices.md) - Audio device management
- [Plugin System Overview](Plugin-System-Overview.md)
- [Custom Colors Theming](Custom-Colors-Theming.md)
- [Performance Caching](Performance-Caching.md)