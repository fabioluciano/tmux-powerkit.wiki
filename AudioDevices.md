# AudioDevices Plugin

Display and switch audio input/output devices from the status bar.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `SwitchAudioSource` (macOS) | Yes (macOS) | Audio device switching utility |
| `pactl` (Linux) | Yes (Linux) | PulseAudio control utility |

## Basic Usage

```bash
set -g @powerkit_plugins 'audiodevices'
```

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_audiodevices_icon` | `` | Default icon (for both mode) |
| `@powerkit_plugin_audiodevices_input_icon` | `` | Input device icon |
| `@powerkit_plugin_audiodevices_output_icon` | `` | Output device icon |
| `@powerkit_plugin_audiodevices_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_audiodevices_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_audiodevices_show` | `both` | Display mode: `both`, `input`, `output`, `off` |
| `@powerkit_plugin_audiodevices_separator` | ` \| ` | Separator between input/output (both mode) |
| `@powerkit_plugin_audiodevices_max_length` | `15` | Max device name length |
| `@powerkit_plugin_audiodevices_cache_ttl` | `15` | Cache time in seconds |
| `@powerkit_plugin_audiodevices_input_key` | `C-q` | Input selector keybinding (prefix + key) |
| `@powerkit_plugin_audiodevices_output_key` | `C-u` | Output selector keybinding (prefix + key) |

## Configuration Examples

### Icons

```bash
# Default icon (used when showing both)
set -g @powerkit_plugin_audiodevices_icon '󰓃'

# Input device icon
set -g @powerkit_plugin_audiodevices_input_icon ''

# Output device icon
set -g @powerkit_plugin_audiodevices_output_icon '󰕾'
```

### Display Mode

```bash
# Show both input and output
set -g @powerkit_plugin_audiodevices_show 'both'

# Show only input device
set -g @powerkit_plugin_audiodevices_show 'input'

# Show only output device
set -g @powerkit_plugin_audiodevices_show 'output'

# Hide from status bar (keybindings still work)
set -g @powerkit_plugin_audiodevices_show 'off'
```

### Separator (for 'both' mode)

```bash
set -g @powerkit_plugin_audiodevices_separator ' | '
```

### Device Name Length

```bash
# Truncate long device names
set -g @powerkit_plugin_audiodevices_max_length '15'
```

### Colors

```bash
set -g @powerkit_plugin_audiodevices_accent_color 'secondary'
set -g @powerkit_plugin_audiodevices_accent_color_icon 'active'
```

### Cache

```bash
# Cache TTL in seconds
set -g @powerkit_plugin_audiodevices_cache_ttl '15'
```

### Interactive Selectors

```bash
# Keybinding to open input device selector (prefix + key)
set -g @powerkit_plugin_audiodevices_input_key 'C-q'

# Keybinding to open output device selector (prefix + key)
set -g @powerkit_plugin_audiodevices_output_key 'C-u'
```

## Behavior

The plugin:

1. Detects the audio system (PulseAudio on Linux, SwitchAudioSource on macOS)
2. Displays current input and/or output device names
3. Provides interactive selectors for switching devices

**Key Feature:** Keybindings work even when `show='off'`, allowing you to use the device selector without cluttering the status bar.

## Platform Support

| Platform | Support | Notes |
|----------|---------|-------|
| Linux | ✅ | Requires PulseAudio (`pactl`) |
| macOS | ✅ | Requires SwitchAudioSource |
| WSL | ❌ | Audio passthrough varies |

### Requirements

**Linux:**
```bash
sudo apt install pulseaudio-utils  # pactl
```

**macOS:**
```bash
brew install switchaudio-osx
```

## Example Configurations

### Show Both Devices

```bash
set -g @powerkit_plugins 'audiodevices'
set -g @powerkit_plugin_audiodevices_show 'both'
set -g @powerkit_plugin_audiodevices_separator ' → '
```

### Output Only (Minimal)

```bash
set -g @powerkit_plugins 'audiodevices'
set -g @powerkit_plugin_audiodevices_show 'output'
set -g @powerkit_plugin_audiodevices_max_length '20'
```

### Hidden with Keybindings

```bash
set -g @powerkit_plugins 'audiodevices'
# Hide from status bar
set -g @powerkit_plugin_audiodevices_show 'off'
# But keep keybindings active
set -g @powerkit_plugin_audiodevices_input_key 'C-q'
set -g @powerkit_plugin_audiodevices_output_key 'C-u'
```

### Custom Keys

```bash
set -g @powerkit_plugin_audiodevices_input_key 'C-q'
set -g @powerkit_plugin_audiodevices_output_key 'C-u'
```

## All Options

| Option | Default | Description |
|--------|---------|-------------|
| `icon` | `󰓃` | Default icon |
| `input_icon` | `` | Input device icon |
| `output_icon` | `󰕾` | Output device icon |
| `accent_color` | `secondary` | Content background color |
| `accent_color_icon` | `active` | Icon background color |
| `show` | `both` | Display mode: `both`, `input`, `output`, `off` |
| `separator` | ` \| ` | Separator between input/output |
| `max_length` | `15` | Max device name length |
| `cache_ttl` | `15` | Cache time in seconds |
| `input_key` | `C-q` | Keybinding for input selector |
| `output_key` | `C-u` | Keybinding for output selector |

## Display Modes

| Mode | Description |
|------|-------------|
| `both` | Show both input and output devices |
| `input` | Show only input device |
| `output` | Show only output device |
| `off` | Hide from status bar (keybindings still work) |

## Interactive Features

### Input Device Selector

Press `prefix + Ctrl-q` (default) to open an interactive input device selector:
- Lists all available input devices
- Use arrow keys or type to filter
- Press Enter to switch device

### Output Device Selector

Press `prefix + Ctrl-u` (default) to open an interactive output device selector:
- Lists all available output devices
- Use arrow keys or type to filter
- Press Enter to switch device

## Troubleshooting

### No devices showing

1. Check audio system is running:
   ```bash
   # Linux
   pactl info
   
   # macOS
   SwitchAudioSource -a
   ```

2. Verify dependencies:
   ```bash
   # Linux
   which pactl
   
   # macOS
   which SwitchAudioSource
   ```

### Device names too long

Set a maximum length:
```bash
set -g @powerkit_plugin_audiodevices_max_length '12'
```
