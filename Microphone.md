# Microphone Plugin

Display microphone activity status with mute toggle functionality.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `pactl` (Linux) | Yes (Linux) | PulseAudio control utility |

Note: On Linux, falls back to `amixer` if PulseAudio is not available. Not supported on macOS.

## Basic Usage

```bash
set -g @powerkit_plugins 'microphone'
```

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_microphone_icon` | `` | Active microphone icon |
| `@powerkit_plugin_microphone_muted_icon` | `` | Muted microphone icon |
| `@powerkit_plugin_microphone_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_microphone_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_microphone_cache_ttl` | `1` | Cache time in seconds |
| `@powerkit_plugin_microphone_active_accent_color` | `error` | Color when mic is in use |
| `@powerkit_plugin_microphone_active_accent_color_icon` | `error-strong` | Icon color when mic is in use |
| `@powerkit_plugin_microphone_muted_accent_color` | `warning` | Color when muted |
| `@powerkit_plugin_microphone_muted_accent_color_icon` | `warning-strong` | Icon color when muted |
| `@powerkit_plugin_microphone_mute_key` | `m` | Mute toggle keybinding (prefix + key) |

## Configuration Examples

### Icons

```bash
# Active (unmuted) microphone icon
set -g @powerkit_plugin_microphone_icon '󰍬'

# Muted microphone icon
set -g @powerkit_plugin_microphone_muted_icon '󰍭'
```

### Colors

```bash
# Normal state (idle/unmuted)
set -g @powerkit_plugin_microphone_accent_color 'secondary'
set -g @powerkit_plugin_microphone_accent_color_icon 'active'

# Active state (microphone in use)
set -g @powerkit_plugin_microphone_active_accent_color 'error'
set -g @powerkit_plugin_microphone_active_accent_color_icon 'error-strong'

# Muted state
set -g @powerkit_plugin_microphone_muted_accent_color 'warning'
set -g @powerkit_plugin_microphone_muted_accent_color_icon 'warning-strong'
```

### Mute Toggle

```bash
# Keybinding to toggle mute (prefix + key)
set -g @powerkit_plugin_microphone_mute_key 'm'
```

### Cache

```bash
# Cache TTL in seconds (low for responsiveness)
set -g @powerkit_plugin_microphone_cache_ttl '1'
```

## Behavior

The plugin:

1. Detects if the microphone is muted or actively recording
2. Changes color and icon based on state
3. Provides a keybinding to toggle mute

**States:**
- **Active (error colors):** Microphone is being used by an application
- **Unmuted (default colors):** Microphone is available but not in use
- **Muted (warning colors):** Microphone is muted

## Platform Support

| Platform | Support | Notes |
|----------|---------|-------|
| Linux | ✅ | Requires PulseAudio (`pactl`) or ALSA (`amixer`) |
| macOS | ❌ | Not supported (system-level mic access) |
| WSL | ❌ | Audio passthrough varies |

### Requirements

**Linux:**
```bash
# PulseAudio (preferred)
sudo apt install pulseaudio-utils

# Or ALSA (fallback)
sudo apt install alsa-utils
```

## Example Configurations

### Basic Setup

```bash
set -g @powerkit_plugins 'microphone'
```

### Custom Mute Key

```bash
set -g @powerkit_plugins 'microphone'
set -g @powerkit_plugin_microphone_mute_key 'M'
```

### Subtle Colors

```bash
set -g @powerkit_plugins 'microphone'
set -g @powerkit_plugin_microphone_active_accent_color 'warning'
set -g @powerkit_plugin_microphone_active_accent_color_icon 'warning-strong'
```

### Paranoid Mode (Always Visible)

```bash
set -g @powerkit_plugins 'microphone'
# Low cache TTL for quick updates
set -g @powerkit_plugin_microphone_cache_ttl '1'
```

## All Options

| Option | Default | Description |
|--------|---------|-------------|
| `icon` | `󰍬` | Active/unmuted icon |
| `muted_icon` | `󰍭` | Muted icon |
| `accent_color` | `secondary` | Idle content color |
| `accent_color_icon` | `active` | Idle icon color |
| `active_accent_color` | `error` | Active content color |
| `active_accent_color_icon` | `error-strong` | Active icon color |
| `muted_accent_color` | `warning` | Muted content color |
| `muted_accent_color_icon` | `warning-strong` | Muted icon color |
| `mute_key` | `m` | Keybinding to toggle mute |
| `cache_ttl` | `1` | Cache time in seconds |

## Display States

| State | Icon | Color | Description |
|-------|------|-------|-------------|
| Active | `󰍬` | `error` | Microphone is recording |
| Unmuted | `󰍬` | `secondary` | Microphone available |
| Muted | `󰍭` | `warning` | Microphone is muted |

## Interactive Features

### Mute Toggle

Press `prefix + m` (default) to toggle microphone mute:
- Toggles the default audio source mute state
- Shows a confirmation message in tmux
- Status bar updates immediately

## Troubleshooting

### Plugin not showing

1. Check PulseAudio is running:
   ```bash
   pactl info
   ```

2. Verify you have a microphone:
   ```bash
   pactl list sources short
   ```

### Mute toggle not working

1. Check default source:
   ```bash
   pactl get-default-source
   ```

2. Test manual mute:
   ```bash
   pactl set-source-mute @DEFAULT_SOURCE@ toggle
   ```

### Active detection not working

The plugin checks for active source outputs:
```bash
pactl list short source-outputs
```

If your application doesn't show here, it may be using direct ALSA access.
