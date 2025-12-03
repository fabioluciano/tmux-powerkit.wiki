# Microphone Plugin

The **microphone** plugin displays microphone activity status, showing whether the microphone is active, muted, or inactive with visual indicators and different states.

**⚠️ macOS Limitation**: This plugin is **disabled on macOS** due to privacy protection limitations and unreliable detection methods. macOS users should rely on the system's built-in orange microphone indicator in the menu bar.

## ✨ Features

- **Real-time microphone status** - Detects active/muted/inactive states
- **Linux support** - Works reliably on Linux with PulseAudio/PipeWire
- **Visual mute indicator** - Different icons and text for muted state
- **Conditional display** - Only shows when microphone is in use or muted
- **Intelligent caching** - Fast updates with minimal resource usage

## 📋 Requirements

### Linux
- **PulseAudio/PipeWire** - Standard audio system
- **pactl** command - Usually included with PulseAudio

### macOS
- **Not supported** - Plugin is disabled on macOS due to system limitations

## ⚙️ Configuration

```bash
# Enable microphone plugin
set -g @theme_plugins 'microphone'

# Custom icons
set -g @theme_plugin_microphone_icon ''
set -g @theme_plugin_microphone_muted_icon ''

# Custom colors
set -g @theme_plugin_microphone_accent_color 'blue7'
set -g @theme_plugin_microphone_accent_color_icon 'blue0'

# Cache settings
set -g @theme_plugin_microphone_cache_ttl '1'
```

## 🎨 Display States

| State | Display | Color | Description |
|-------|---------|-------|-------------|
| **Active** | 🎤 ON | Teal | Microphone is active and unmuted |
| **Muted** | 🔇 MUTED | Orange | Microphone is muted |
| **Hidden** | *(nothing)* | - | Microphone is inactive |

## 🔧 Options Reference

| Option | Default | Description |
|--------|---------|-------------|
| `@theme_plugin_microphone_icon` | `` | Icon for active microphone |
| `@theme_plugin_microphone_muted_icon` | `` | Icon for muted microphone |
| `@theme_plugin_microphone_accent_color` | `blue7` | Background color (fallback) |
| `@theme_plugin_microphone_accent_color_icon` | `blue0` | Icon color (fallback) |
| `@theme_plugin_microphone_active_accent_color` | `teal` | Background color when active |
| `@theme_plugin_microphone_active_accent_color_icon` | `green1` | Icon color when active |
| `@theme_plugin_microphone_muted_accent_color` | `orange` | Background color when muted |
| `@theme_plugin_microphone_muted_accent_color_icon` | `yellow` | Icon color when muted |
| `@theme_plugin_microphone_cache_ttl` | `1` | Update frequency (seconds) |
| `@theme_plugin_microphone_mute_key` | `m` | Keybinding for mute toggle |

## ⌨️ Interactive Controls

| Keybinding | Function | Description |
|------------|----------|-------------|
| `prefix + m` | **Mute Toggle** | Toggle microphone mute state with notification |

The mute toggle keybinding is only available when:
- The microphone plugin is enabled
- PulseAudio/PipeWire is available (Linux only)
- A default audio source is configured

## 💡 Tips

- **Quick mute detection** - The plugin quickly detects when microphone is muted
- **Performance optimized** - Uses caching to minimize system calls
- **Conference ready** - Perfect for monitoring microphone status during video calls
- **Privacy indicator** - Always know when your microphone is active

## 🔍 Troubleshooting

### Linux Issues

**Plugin shows nothing:**
```bash
# Check if pactl is available
command -v pactl

# Test microphone detection manually
pactl list sources short
```

**Incorrect status:**
```bash
# Verify PulseAudio is running
systemctl --user status pulseaudio

# Check microphone usage
pactl list source-outputs
```

### macOS Issues

**No microphone detection:**
- Ensure applications have microphone permissions in System Preferences
- Check that audio processes are detectable via system monitoring

**False positives:**
- Some background processes may register as microphone usage
- The plugin filters common system processes automatically

## 📱 Platform Support

| Platform | Support | Notes |
|----------|---------|-------|
| **Linux** | ✅ Full | Requires PulseAudio/PipeWire |
| **macOS** | ✅ Full | Native system process monitoring |
| **WSL** | ⚠️ Partial | Depends on audio system setup |

## 🚀 Advanced Usage

### Custom Styling
```bash
# Custom colors for different states
set -g @theme_plugin_microphone_accent_color 'green'
set -g @theme_plugin_microphone_accent_color_icon 'green1'

# Minimal icons
set -g @theme_plugin_microphone_icon 'MIC'
set -g @theme_plugin_microphone_muted_icon 'MUTED'
```

### Custom Keybinding
```bash
# Change mute toggle key from 'm' to 'u' (for "mUte")
set -g @theme_plugin_microphone_mute_key 'u'

# Disable mute toggle keybinding
set -g @theme_plugin_microphone_mute_key ''
```

### Usage Examples
```bash
# Enable microphone plugin with mute toggle
set -g @theme_plugins 'datetime,microphone,battery'

# Press prefix + m to toggle mute (notification will appear)
# Visual feedback shows current state in status bar
```

### Integration with Other Plugins
```bash
# Combine with audio devices for complete audio monitoring
set -g @theme_plugins 'microphone,audiodevices,volume'
```

## 📚 Related

- **[AudioDevices](AudioDevices)** - Audio device management and selection
- **[Volume](Volume)** - System volume level display
- **[Global Configuration](Global-Configuration)** - Theme-wide settings