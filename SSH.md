# SSH Plugin

Display SSH connection information with intelligent detection across tmux sessions and panes.

## Overview

The SSH plugin detects and displays SSH connections with flexible detection modes:
- **Session-level**: Detects when the entire tmux session was started via SSH
- **Pane-level**: Detects SSH connections in individual tmux panes
- **Current pane**: Shows indicator only when focused pane has an active SSH connection (default)

The plugin automatically extracts connection details (user@hostname) from SSH processes running in tmux panes.

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_ssh_icon` | `` | Icon displayed for SSH sessions |
| `@powerkit_plugin_ssh_format` | `auto` | Display format: `auto`, `indicator`, `host`, `user`, `full` |
| `@powerkit_plugin_ssh_text` | `SSH` | Text shown when format is `indicator` |
| `@powerkit_plugin_ssh_detection_mode` | `current` | Detection mode: `session`, `current`, `any` |
| `@powerkit_plugin_ssh_show_when_local` | `false` | Show "local" indicator when not in SSH |
| `@powerkit_plugin_ssh_active_accent_color` | `warning` | Color when in SSH session |
| `@powerkit_plugin_ssh_active_accent_color_icon` | `warning-strong` | Icon color when in SSH session |

## Detection Modes

| Mode | Description | Use Case |
|------|-------------|----------|
| `session` | Detects only if tmux was started via SSH | Traditional behavior - entire session indicator |
| `current` | Detects SSH only in the focused pane | **Recommended** - Shows SSH info only when you're in an SSH pane |
| `any` | Detects SSH in any pane of the session | Shows indicator if any pane has SSH, even if not focused |

## Display Formats

| Format | Description | Example Output | Context |
|--------|-------------|----------------|---------|
| `auto` | **Recommended** - Automatically shows connection target | `fabioluciano@10.0.1.241` | Pane-level SSH |
| `auto` | Shows user@hostname for session SSH | `deploy@server01` | Session-level SSH |
| `indicator` | Simple text indicator | `SSH` | Any context |
| `host` | Remote host/IP only | `10.0.1.241` or `server01` | Any context |
| `user` | Username only | `fabioluciano` | Any context |
| `full` | Always show user@hostname | `deploy@server01` | Session-level SSH |

## Usage Examples

### Default Behavior (Recommended)

Shows SSH connection target only when focused pane has active SSH:

```bash
# No configuration needed - these are the defaults
set -g @powerkit_plugin_ssh_detection_mode "current"
set -g @powerkit_plugin_ssh_format "auto"
```

**Result**: When you focus a pane running `ssh fabioluciano@10.0.1.241`, you'll see:
```
 fabioluciano@10.0.1.241
```

### Show SSH Indicator for Any Pane

Always show when ANY pane has SSH, regardless of focus:

```bash
set -g @powerkit_plugin_ssh_detection_mode "any"
set -g @powerkit_plugin_ssh_format "indicator"
```

### Session-Level Detection Only

Traditional behavior - detect only if tmux session started via SSH:

```bash
set -g @powerkit_plugin_ssh_detection_mode "session"
set -g @powerkit_plugin_ssh_format "full"
```

### Show Only Hostname

Display just the remote hostname:

```bash
set -g @powerkit_plugin_ssh_format "host"
```

**Result**: `10.0.1.241` or `server01`

### Custom Colors for SSH

Make SSH indicator more prominent:

```bash
set -g @powerkit_plugin_ssh_active_accent_color "error"
set -g @powerkit_plugin_ssh_active_accent_color_icon "error-strong"
```

## How It Works

### Pane-Level Detection (detection_mode: `current` or `any`)

The plugin inspects running processes in tmux panes to find SSH connections:

1. Gets the PID of each tmux pane
2. Scans child processes for `ssh` commands
3. Extracts the connection target from command line (e.g., `ssh user@host`)
4. Filters out non-connection SSH processes (ssh-agent, ssh-keygen, etc.)

**Supported SSH command formats**:
- `ssh user@hostname`
- `ssh hostname`
- `ssh -p 2222 user@hostname`
- `ssh -i key.pem user@hostname`

### Session-Level Detection (detection_mode: `session`)

Uses environment variables set by SSH:
- `SSH_CLIENT`
- `SSH_TTY`
- `SSH_CONNECTION`
- Parent process inspection for `sshd`

## Notes

- **Default behavior changed**: Now detects pane-level SSH instead of just session-level
- Hidden by default when not in an SSH session (set `@powerkit_plugin_ssh_show_when_local "true"` to always show)
- Works with nested SSH sessions
- Automatically updates when switching between panes
- Performance optimized with process caching
