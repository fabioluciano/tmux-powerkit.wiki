# Audio Devices Plugin

Monitor and control your system's audio input and output devices directly from tmux.

## Overview

The audiodevices plugin displays current audio devices in your status bar and provides interactive keybindings to quickly switch between available input (microphones) and output (speakers/headphones) devices. Perfect for users who work with multiple audio setups or frequently switch between devices.

**🔄 Cross-Platform**: This plugin works seamlessly across Linux (PulseAudio/PipeWire) and macOS systems, automatically detecting the appropriate audio subsystem.

## Features

- **Real-time Display**: Shows currently active input and output devices
- **Interactive Switching**: Quick device selection via keybindings  
- **Full PipeWire/PulseAudio Support**: Native compatibility with modern Linux audio systems
- **Cross-Platform Support**: Works seamlessly on Linux and macOS
- **Smart Caching**: Optimized performance with configurable cache TTL
- **Device Name Truncation**: Keeps status bar clean with length limits
- **Conditional Display**: Hide plugin completely when set to 'off'

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@theme_plugin_audiodevices_show` | `both` | Display mode: `off`, `input`, `output`, or `both` |
| `@theme_plugin_audiodevices_input_icon` | `🎤` | Icon for input devices (microphones) |
| `@theme_plugin_audiodevices_output_icon` | `🔊` | Icon for output devices (speakers) |
| `@theme_plugin_audiodevices_separator` | ` \| ` | Separator between input and output |
| `@theme_plugin_audiodevices_accent_color` | `blue7` | Default accent color |
| `@theme_plugin_audiodevices_accent_color_icon` | `blue0` | Default icon accent color |
| `@theme_plugin_audiodevices_cache_ttl` | `5` | Cache time in seconds |
| `@theme_plugin_audiodevices_max_length` | `15` | Maximum device name length |
| `@theme_plugin_audiodevices_input_key` | `J` | Keybinding for input device selector |
| `@theme_plugin_audiodevices_output_key` | `O` | Keybinding for output device selector |

## Interactive Keybindings

### Input Device Selector

**Keybinding**: `prefix + J`

Opens an interactive menu to select audio input devices (microphones).

```
┌─ Select Audio Input Device ──────────────────────┐
│                                                   │
│ 🎤  Fifine K658 Microphone                       │
│     Built-in Microphone                          │
│     USB Headset Mic                              │
│                                                   │
└───────────────────────────────────────────────────┘
```

### Output Device Selector  

**Keybinding**: `prefix + O`

Opens an interactive menu to select audio output devices (speakers/headphones).

```
┌─ Select Audio Output Device ─────────────────────┐
│                                                   │
│ 🔊  DX3 Pro+ Headphones                          │
│     Built-in Speakers                            │
│     Bluetooth Headphones                         │
│     HDMI Audio                                   │
│                                                   │
└───────────────────────────────────────────────────┘
```

## Configuration Examples

### Basic Setup

```bash
set -g @theme_plugins 'audiodevices'
```

### Show Only Output Devices

```bash
set -g @theme_plugin_audiodevices_show 'output'
```

### Custom Icons and Separator

```bash
# Use alternative icons
set -g @theme_plugin_audiodevices_input_icon '🎙️'
set -g @theme_plugin_audiodevices_output_icon '🎧'
set -g @theme_plugin_audiodevices_separator ' → '
```

### Custom Keybindings

```bash
# Use different keys for device selection
set -g @theme_plugin_audiodevices_input_key 'M'      # prefix + M for microphone
set -g @theme_plugin_audiodevices_output_key 'S'     # prefix + S for speakers
```

### Performance Tuning

```bash
# Faster updates for real-time switching
set -g @theme_plugin_audiodevices_cache_ttl '2'

# Longer device names for detailed view
set -g @theme_plugin_audiodevices_max_length '25'
```

## Status Bar Display Examples

### Both Devices (Default)
```
🎤 Fifine K658 ... | 🔊 DX3 Pro+ Hea...
```

### Input Only
```
🎤 Fifine K658 Microphone
```

### Output Only  
```
🔊 DX3 Pro+ Headphones
```

### Custom Icons and Separator
```
🎙️ Studio Mic → 🎧 Gaming Headset
```

## System Requirements

### Linux
- **PulseAudio**: Standard on most distributions
- **PipeWire**: Modern audio system (auto-detected)
- Commands used: `pactl`, `pw-cli` (if available)

### macOS
- **SwitchAudioSource**: Required dependency, must be installed manually
- Install via Homebrew: `brew install switchaudio-osx`
- Plugin will not display if tool is unavailable (silently disabled)

## Troubleshooting

### Plugin Not Visible

If the audiodevices plugin doesn't appear in your status bar:

1. **Check Dependencies (macOS)**:
   ```bash
   # Verify SwitchAudioSource is installed
   which SwitchAudioSource
   
   # Install if missing
   brew install switchaudio-osx
   ```

2. **Check Dependencies (Linux)**:
   ```bash
   # Verify PulseAudio
   which pactl
   
   # Verify PipeWire (alternative)
   which pw-cli
   ```

### No Devices Shown

1. **Check Audio System**:
   ```bash
   # Linux - PulseAudio
   pactl list short sinks
   pactl list short sources
   
   # Linux - PipeWire  
   pw-cli list-objects
   
   # macOS
   SwitchAudioSource -a
   ```

2. **Verify Plugin Configuration**:
   ```bash
   # Check if plugin is enabled
   tmux show-options -g | grep theme_plugins
   
   # Check plugin settings
   tmux show-options -g | grep audiodevices
   ```

### Plugin Shows Empty or No Content

If the audiodevices plugin appears empty or doesn't show device names:

1. **PipeWire/PulseAudio Detection**:
   ```bash
   # Test device detection directly
   pactl get-default-sink
   pactl get-default-source
   
   # Verify device descriptions
   pactl list sinks | grep -A 1 "Description:"
   pactl list sources | grep -A 1 "Description:"
   ```

2. **Plugin Configuration**:
   ```bash
   # Check current show setting
   tmux show-option -g @theme_plugin_audiodevices_show
   
   # Reset to default if needed
   tmux set-option -g @theme_plugin_audiodevices_show 'both'
   ```

3. **Cache Issues**:
   ```bash
   # Clear plugin cache
   rm -f ~/.cache/tmux-tokyo-night/audiodevices_*
   
   # Force refresh with lower TTL
   tmux set-option -g @theme_plugin_audiodevices_cache_ttl '1'
   ```

### Keybindings Not Working

1. **Verify Keybinding Registration**:
   ```bash
   tmux list-keys | grep -E "(J|O)"
   ```

2. **Check Helper Script**:
   ```bash
   # Test input selector
   ~/.config/tmux/plugins/tmux-tokyo-night/src/helpers/audio_device_selector.sh input
   
   # Test output selector  
   ~/.config/tmux/plugins/tmux-tokyo-night/src/helpers/audio_device_selector.sh output
   ```

### Device Names Truncated

Increase the maximum length setting:
```bash
set -g @theme_plugin_audiodevices_max_length '30'
```

## System Compatibility

### Linux Audio Systems

**PipeWire** (Recommended):
- Modern audio server with low latency
- Full compatibility with plugin device detection
- Automatic fallback from PulseAudio commands

**PulseAudio**:
- Traditional Linux audio system
- Full support for device switching and monitoring
- Uses `pactl` for device management

### macOS Audio

**Requirements**: [SwitchAudioSource](https://github.com/deweller/SwitchAudioSource)
```bash
brew install switchaudio-osx
```

## Advanced Usage

### Integration with Other Tools

The plugin works alongside other audio management tools:

- **pavucontrol**: GUI volume control (Linux)
- **qpwgraph**: PipeWire connection graph (Linux) 
- **Audio MIDI Setup**: System audio configuration (macOS)

### Display Configuration Examples

```bash
# Show only output devices (speakers/headphones)
set -g @theme_plugin_audiodevices_show 'output'

# Show only input devices (microphones)
set -g @theme_plugin_audiodevices_show 'input'

# Show both input and output (default)
set -g @theme_plugin_audiodevices_show 'both'

# Hide plugin completely
set -g @theme_plugin_audiodevices_show 'off'

# Monitor mode - show devices but disable switching
set -g @theme_plugin_audiodevices_input_key ''
set -g @theme_plugin_audiodevices_output_key ''

# Fast refresh for real-time updates
set -g @theme_plugin_audiodevices_cache_ttl '1'
```

## Plugin Architecture

The audiodevices plugin follows the standard Tokyo Night plugin architecture:

- **Plugin File**: `src/plugin/audiodevices.sh`
- **Helper Script**: `src/helpers/audio_device_selector.sh`
- **Configuration**: `src/defaults.sh`
- **Cross-Platform Support**: Automatic system detection
- **Caching System**: Performance optimization with TTL

## Related Documentation

- [Plugin System Overview](Plugin-System-Overview.md)
- [Interactive Keybindings](Interactive-Keybindings.md)
- [Performance Caching](Performance-Caching.md)
- [Custom Colors Theming](Custom-Colors-Theming.md)