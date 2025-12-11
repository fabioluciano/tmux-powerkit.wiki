# SSH Plugin

Display an indicator when running in an SSH session.

## Overview

The SSH plugin shows a visual indicator when the current tmux session is running over SSH, helping you distinguish between local and remote sessions.

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_ssh_icon` | `` | Icon displayed for SSH sessions |
| `@powerkit_plugin_ssh_format` | `indicator` | Display format: `indicator`, `host`, `user`, `full` |
| `@powerkit_plugin_ssh_text` | `SSH` | Text shown when format is `indicator` |
| `@powerkit_plugin_ssh_show_when_local` | `false` | Show "local" indicator when not in SSH |
| `@powerkit_plugin_ssh_active_accent_color` | `warning` | Color when in SSH session |

## Display Formats

| Format | Description | Example Output |
|--------|-------------|----------------|
| `indicator` | Simple text indicator | `SSH` |
| `host` | Remote host IP address | `192.168.1.100` |
| `user` | Current username | `deploy` |
| `full` | user@hostname format | `deploy@server01` |

## Usage Examples

### Basic Indicator

```bash
set -g @powerkit_plugin_ssh_format "indicator"
```

### Full User@Host Display

```bash
set -g @powerkit_plugin_ssh_format "full"
set -g @powerkit_plugin_ssh_active_accent_color "error"
```

## Notes

- Hidden by default when not in an SSH session
- Works with nested SSH sessions
