# Now Playing Plugin

Display currently playing media from various music players in your status bar.

## Overview

The nowplaying plugin displays media information from the best available backend on your system. It provides a unified solution for displaying media information from any compatible player.

**🔄 Cross-Platform**: Automatically detects the best available media backend on your system.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `playerctl` (Linux) | Yes (Linux) | MPRIS-compatible media player controller |
| `osascript` (macOS) | Yes (macOS) | AppleScript command-line tool (built-in on macOS) |

## Features

- **Auto-Detection**: Automatically finds and uses the best available media backend
- **Custom Formatting**: Configurable display format with artist, track, and album placeholders
- **Length Control**: Configurable maximum length to keep status bar clean
- **Player Filtering**: Option to ignore specific players when using playerctl

## Supported Backends

| Platform | Backend | Description |
|----------|---------|-------------|
| macOS | osascript | Apple Music and Spotify via AppleScript |
| Linux | playerctl | Any MPRIS-compatible player (Spotify, VLC, Firefox, etc.) |

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_nowplaying_icon` | `󰝚` | Icon for media display |
| `@powerkit_plugin_nowplaying_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_nowplaying_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_nowplaying_format` | `%artist% - %track%` | Display format |
| `@powerkit_plugin_nowplaying_max_length` | `40` | Maximum display length (0 = no limit) |
| `@powerkit_plugin_nowplaying_not_playing` | `` | What to show when not playing (empty = hide) |
| `@powerkit_plugin_nowplaying_ignore_players` | `IGNORE` | Players to ignore with playerctl (comma-separated) |
| `@powerkit_plugin_nowplaying_cache_ttl` | `5` | Cache time in seconds |

## Configuration Examples

### Basic Setup

```bash
set -g @powerkit_plugins 'nowplaying'
```

### Custom Format

```bash
# Show only track name
set -g @powerkit_plugin_nowplaying_format '%track%'

# Show album and track
set -g @powerkit_plugin_nowplaying_format '%album%: %track%'

# Full format with custom separator
set -g @powerkit_plugin_nowplaying_format '%artist% • %track% (%album%)'
```

### Player Filtering (Linux)

```bash
# Ignore certain players
set -g @powerkit_plugin_nowplaying_ignore_players 'firefox,chromium'
```

### Custom Icons and Length

```bash
# Custom icon
set -g @powerkit_plugin_nowplaying_icon '♫'

# Longer display
set -g @powerkit_plugin_nowplaying_max_length '50'

# Show something when not playing
set -g @powerkit_plugin_nowplaying_not_playing 'No music'
```

## Format Placeholders

| Placeholder | Description |
|-------------|-------------|
| `%artist%` | Artist name |
| `%track%` | Track/song title |
| `%album%` | Album name |

## Status Bar Display Examples

### Default Format
```
🎵 Artist Name - Track Title
```

### Custom Format
```
♫ Album Name: Track Title
```

### When Not Playing (if configured)
```
🎵 No music
```

## System Requirements

### macOS
- **osascript**: Built-in (for Apple Music/Spotify)

### Linux
- **playerctl**: Available in most distributions
  ```bash
  # Ubuntu/Debian
  sudo apt install playerctl

  # Arch Linux
  sudo pacman -S playerctl

  # Fedora
  sudo dnf install playerctl
  ```

## Troubleshooting

### No Media Information Shown

1. **Check if players are running**:
   ```bash
   # Linux - check MPRIS players
   playerctl -l

   # macOS - check if Spotify/Music is running
   osascript -e 'tell application "Spotify" to get player state'
   ```

2. **Test backend manually**:
   ```bash
   # Test the plugin directly
   ~/.config/tmux/plugins/tmux-powerkit/src/plugin/nowplaying.sh
   ```

3. **Check ignored players**:
   ```bash
   # Make sure your player isn't in the ignore list
   tmux show-options -g | grep nowplaying_ignore
   ```

### Information Too Long

Reduce the maximum length:
```bash
set -g @powerkit_plugin_nowplaying_max_length '20'
```

## Advanced Usage

### Integration with Media Keys

The plugin displays information but doesn't control playback. For media control, use:

- **macOS**: Built-in media keys
- **Linux**: `playerctl` commands:
  ```bash
  playerctl play-pause
  playerctl next
  playerctl previous
  ```

### Multiple Player Support

When multiple players are active, the plugin will show information from the first active player found. Use the ignore list to control priority:

```bash
# Prioritize Spotify over browser players
set -g @powerkit_plugin_nowplaying_ignore_players 'firefox,chromium,chrome'
```
