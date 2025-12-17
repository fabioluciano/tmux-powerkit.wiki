# SSH Plugin

Display SSH connection information with intelligent detection across tmux sessions and panes.

## Overview

The SSH plugin detects and displays SSH connections with flexible detection modes:
- **Session-level**: Detects when tmux session was started via SSH (environment variables)
- **Pane-level**: Detects SSH connections running in tmux panes

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_ssh_icon` | `` | Icon displayed for SSH sessions |
| `@powerkit_plugin_ssh_format` | `auto` | Display format: `auto`, `indicator`, `host`, `user` |
| `@powerkit_plugin_ssh_text` | `SSH` | Text shown when format is `indicator` |
| `@powerkit_plugin_ssh_detection_mode` | `any` | Detection mode: `session`, `pane`, `any` |
| `@powerkit_plugin_ssh_active_accent_color` | `warning` | Color when in SSH session |
| `@powerkit_plugin_ssh_active_accent_color_icon` | `warning-strong` | Icon color when in SSH session |

## Detection Modes

| Mode | Description | Use Case |
|------|-------------|----------|
| `session` | Detects only if tmux was started via SSH | Traditional behavior - entire session indicator |
| `pane` | Detects SSH only in current pane processes | Shows SSH when pane has active ssh process |
| `any` | **Default** - Detects both session and pane SSH | Most comprehensive detection |

## Display Formats

| Format | Description | Example Output |
|--------|-------------|----------------|
| `auto` | **Default** - Shows user@hostname | `deploy@server01` |
| `indicator` | Simple text indicator | `SSH` |
| `host` | Remote host/IP only | `server01` |
| `user` | Username only | `deploy` |

## Usage Examples

### Default Behavior

Detects SSH at session or pane level, shows user@hostname:

```bash
# No configuration needed - these are the defaults
set -g @powerkit_plugin_ssh_detection_mode "any"
set -g @powerkit_plugin_ssh_format "auto"
```

### Session-Level Detection Only

Traditional behavior - detect only if tmux session started via SSH:

```bash
set -g @powerkit_plugin_ssh_detection_mode "session"
```

### Pane-Level Detection Only

Detect SSH processes running in current pane:

```bash
set -g @powerkit_plugin_ssh_detection_mode "pane"
```

### Simple Indicator

Show just "SSH" text instead of connection details:

```bash
set -g @powerkit_plugin_ssh_format "indicator"
set -g @powerkit_plugin_ssh_text "SSH"
```

### Custom Colors

Make SSH indicator more prominent:

```bash
set -g @powerkit_plugin_ssh_active_accent_color "error"
set -g @powerkit_plugin_ssh_active_accent_color_icon "error-strong"
```

## How It Works

### Session-Level Detection

Uses environment variables set by SSH:
- `SSH_CLIENT`
- `SSH_TTY`
- `SSH_CONNECTION`

### Pane-Level Detection

1. Gets the PID of the current tmux pane
2. Scans process and children for `ssh` command
3. Displays if found

## Notes

- Hidden when not in an SSH session
- Works with nested SSH sessions
- Automatically updates when switching between panes
