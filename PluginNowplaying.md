# Plugin: nowplaying

Display currently playing music track from various media players with customizable formatting.

## Screenshot

```
  Drake - God's Plan         # Playing
  Beethoven - Symphony No. 9  # Playing (classical)
  Taylor Swift - Anti...      # Truncated title
```

## Requirements

| Property | Value |
|----------|-------|
| **Platform** | macOS, Linux |
| **Dependencies** | `osascript` (macOS) or `nowplaying-cli` (macOS), `playerctl` (Linux) |
| **Content Type** | dynamic |
| **Presence** | conditional |

## Installation

```bash
# macOS - osascript is built-in (supports Music and Spotify only)
# For broader app support, install nowplaying-cli:
brew install nowplaying-cli

# Linux (Debian/Ubuntu)
sudo apt install playerctl

# Linux (Arch)
sudo pacman -S playerctl

# Linux (Fedora)
sudo dnf install playerctl
```

## Quick Start

```bash
# Enable plugin
set -g @powerkit_plugins "nowplaying"
```

## Configuration Example

```bash
# Enable plugin
set -g @powerkit_plugins "nowplaying"

# Format string (%artist%, %title%, %album%)
set -g @powerkit_plugin_nowplaying_format "%artist% - %title%"

# Maximum display length
set -g @powerkit_plugin_nowplaying_max_length "40"
set -g @powerkit_plugin_nowplaying_truncate_suffix "..."

# Text when not playing (empty = hide plugin)
set -g @powerkit_plugin_nowplaying_not_playing ""

# Backend selection
set -g @powerkit_plugin_nowplaying_backend "auto"  # auto, nowplaying-cli, osascript, playerctl

# Ignore specific players (Linux only, comma-separated)
set -g @powerkit_plugin_nowplaying_ignore_players "chromium,firefox"

# Icons
set -g @powerkit_plugin_nowplaying_icon ""       # Playing icon
set -g @powerkit_plugin_nowplaying_icon_paused ""  # Paused icon

# Cache duration (seconds)
set -g @powerkit_plugin_nowplaying_cache_ttl "5"

# Show only on threshold (not applicable for nowplaying)
set -g @powerkit_plugin_nowplaying_show_only_on_threshold "false"
```

## Options Reference

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_plugin_nowplaying_format` | string | `%artist% - %title%` | Format string with placeholders |
| `@powerkit_plugin_nowplaying_max_length` | number | `40` | Maximum display length (truncates if exceeded) |
| `@powerkit_plugin_nowplaying_truncate_suffix` | string | `...` | Suffix for truncated text |
| `@powerkit_plugin_nowplaying_not_playing` | string | `` | Text when not playing (empty = hide plugin) |
| `@powerkit_plugin_nowplaying_backend` | string | `auto` | Backend: `auto`, `nowplaying-cli`, `osascript`, `playerctl` |
| `@powerkit_plugin_nowplaying_ignore_players` | string | `` | Comma-separated player names to ignore (Linux only) |
| `@powerkit_plugin_nowplaying_icon` | icon | `` | Icon when music is playing |
| `@powerkit_plugin_nowplaying_icon_paused` | icon | `` | Icon when music is paused |
| `@powerkit_plugin_nowplaying_cache_ttl` | number | `5` | Cache duration in seconds |
| `@powerkit_plugin_nowplaying_show_only_on_threshold` | bool | `false` | Only show when warning or critical threshold exceeded |

## States

| State | Condition | Visibility |
|-------|-----------|------------|
| `active` | Music is playing | Visible |
| `inactive` | No music playing or paused | Hidden (unless `not_playing` is set) |

## Health Levels

| Level | Condition | Color |
|-------|-----------|-------|
| `ok` | Always | Green |

## Context Values

| Context | Description |
|---------|-------------|
| `playing` | Music is currently playing |
| `paused` | Music is paused |
| `stopped` | No active playback |

## Format String

The `format` option supports these placeholders:

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `%artist%` | Artist name | `Drake` |
| `%title%` | Track title | `God's Plan` |
| `%album%` | Album name | `Scorpion` |

### Format Examples

| Format | Output |
|--------|--------|
| `%artist% - %title%` | `Drake - God's Plan` |
| `%title%` | `God's Plan` |
| `%title% (%artist%)` | `God's Plan (Drake)` |
| `🎵 %title%` | `🎵 God's Plan` |
| `%artist% / %title% / %album%` | `Drake / God's Plan / Scorpion` |

## Backend Selection

### macOS

| Backend | Apps Supported | Installation | Notes |
|---------|---------------|--------------|-------|
| `nowplaying-cli` | **ALL** (Music, Spotify, Safari, Chrome, VLC, etc.) | `brew install nowplaying-cli` | **Recommended** - works with any app using macOS Now Playing API |
| `osascript` | Music, Spotify only | Built-in | Faster but limited app support |
| `auto` | Tries `nowplaying-cli` first, falls back to `osascript` | - | Default |

### Linux

| Backend | Notes |
|---------|-------|
| `playerctl` | Supports all MPRIS2-compatible players |
| `auto` | Uses `playerctl` |

## Supported Applications

### macOS (with nowplaying-cli)

- Apple Music
- Spotify
- Safari (web players)
- Google Chrome/Chromium (web players)
- Firefox (web players)
- VLC
- QuickTime
- Any app using macOS Now Playing API

### macOS (with osascript)

- Apple Music
- Spotify

### Linux (with playerctl)

- Spotify
- VLC
- Rhythmbox
- Clementine
- Audacious
- MPD (with mpDris2)
- Chrome/Chromium (with MPRIS extension)
- Firefox (with MPRIS extension)
- Any MPRIS2-compatible player

## Examples

### Minimal Configuration

```bash
set -g @powerkit_plugins "nowplaying"
```

### Show Title Only

```bash
set -g @powerkit_plugins "nowplaying"
set -g @powerkit_plugin_nowplaying_format "%title%"
```

### Include Album

```bash
set -g @powerkit_plugins "nowplaying"
set -g @powerkit_plugin_nowplaying_format "%artist% - %title% [%album%]"
```

### Short Display with Custom Truncation

```bash
set -g @powerkit_plugins "nowplaying"
set -g @powerkit_plugin_nowplaying_max_length "25"
set -g @powerkit_plugin_nowplaying_truncate_suffix "…"
```

### Show "Not Playing" Text

```bash
set -g @powerkit_plugins "nowplaying"
set -g @powerkit_plugin_nowplaying_not_playing "♪ No music"
```

### Force Specific Backend (macOS)

```bash
set -g @powerkit_plugins "nowplaying"
set -g @powerkit_plugin_nowplaying_backend "nowplaying-cli"
```

### Ignore Browsers (Linux)

```bash
set -g @powerkit_plugins "nowplaying"
set -g @powerkit_plugin_nowplaying_ignore_players "chromium,firefox"
```

## Truncation Behavior

When track info exceeds `max_length`:

1. Full text is truncated to `max_length - suffix_length`
2. Truncation suffix is appended
3. Leading/trailing separators are cleaned up

Example with `max_length="20"` and `format="%artist% - %title%"`:

| Original | Truncated |
|----------|-----------|
| `The Beatles - Hey Jude` | `The Beatles - He...` |
| `Drake - God's Plan` | `Drake - God's Pl...` |

## Troubleshooting

### Plugin Not Showing (macOS)

1. Check if music is playing:
   ```bash
   osascript -e 'tell application "Music" to player state'
   # or
   nowplaying-cli get playbackRate
   ```

2. Verify backend is working:
   ```bash
   # For osascript
   osascript -e 'tell application "Spotify" to name of current track'

   # For nowplaying-cli
   nowplaying-cli get title
   ```

3. Install nowplaying-cli for broader app support:
   ```bash
   brew install nowplaying-cli
   ```

### Plugin Not Showing (Linux)

1. Check if playerctl detects players:
   ```bash
   playerctl -l
   ```

2. Verify music is playing:
   ```bash
   playerctl status
   playerctl metadata
   ```

3. Ensure player supports MPRIS2:
   ```bash
   dbus-send --print-reply --dest=org.freedesktop.DBus \
     /org/freedesktop/DBus org.freedesktop.DBus.ListNames
   ```

### Wrong App Showing (Linux)

Use the `ignore_players` option:

```bash
set -g @powerkit_plugin_nowplaying_ignore_players "chromium,firefox"
```

### Track Info Not Updating

- Cache TTL is 5 seconds by default
- Reduce cache for faster updates:
  ```bash
  set -g @powerkit_plugin_nowplaying_cache_ttl "2"
  ```

### Empty Artist or Title

- Some players don't provide all metadata
- Adjust format string:
  ```bash
  set -g @powerkit_plugin_nowplaying_format "%title%"
  ```

### "null" or "literal null" Showing

- Some backends return literal "null" for missing data
- Plugin automatically filters these out
- If issue persists, try different backend

## Related Plugins

- [PluginVolume](PluginVolume) - System volume control
- [PluginAudiodevices](PluginAudiodevices) - Audio device selection
- [PluginMicrophone](PluginMicrophone) - Microphone status
