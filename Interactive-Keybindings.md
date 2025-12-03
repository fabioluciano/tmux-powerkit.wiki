# Interactive Keybindings

Tokyo Night includes powerful interactive features accessible via keybindings.

## Built-in Interactive Features

### Options Viewer

**Keybinding**: `prefix + ?`

Browse all available theme options and their current values.

```
┌─ Tokyo Night Theme Options ──────────────────────┐
│                                                   │
│ @theme_variation              night              │
│ @theme_plugins                datetime,battery   │
│ @theme_status_position        bottom             │
│ @theme_left_separator                           │
│ @theme_right_separator                          │
│ @theme_session_icon           auto               │
│                                                   │
│ [Plugin Options]                                 │
│ @theme_plugin_datetime_format %b %d %H:%M       │
│ @theme_plugin_battery_icon    󰁹                 │
│                                                   │
└───────────────────────────────────────────────────┘
```

**Features:**
- View all theme settings
- See current plugin configuration
- Check default values
- Scrollable interface

**Usage:**
1. Press `prefix + ?`
2. Scroll with arrow keys or Page Up/Down
3. Press `q` to close

### Keybindings Viewer

**Keybinding**: `prefix + B`

Browse all tmux keybindings (not just theme-specific).

```
┌─ Tmux Keybindings ───────────────────────────────┐
│                                                   │
│ prefix + c        Create new window              │
│ prefix + ,        Rename window                  │
│ prefix + &        Kill window                    │
│ prefix + %        Split horizontally             │
│ prefix + "        Split vertically               │
│ prefix + ?        Options viewer                 │
│ prefix + B        Keybindings viewer (this)      │
│ prefix + K        Kubernetes context selector    │
│ prefix + N        Kubernetes namespace selector  │
│                                                   │
└───────────────────────────────────────────────────┘
```

**Features:**
- Complete keybinding reference
- Searchable/scrollable
- Includes custom and default bindings
- Updates based on your configuration

**Usage:**
1. Press `prefix + B`
2. Scroll through bindings
3. Press `q` to close

### Kubernetes Context Selector

**Keybinding**: `prefix + K`

**Requires**: [Kubernetes plugin](Kubernetes) enabled and kubectl installed

Interactive menu to switch kubectl contexts.

```
┌─ Select Kubernetes Context ──────────────────────┐
│                                                   │
│ > production                                     │
│   staging                                        │
│   development                                    │
│   minikube                                       │
│   docker-desktop                                 │
│                                                   │
└───────────────────────────────────────────────────┘
```

**Features:**
- Lists all contexts from kubeconfig
- Shows current context (highlighted)
- Arrow key navigation
- Enter to select, `q` to cancel

**Usage:**
1. Press `prefix + K`
2. Navigate with ↑/↓ arrows
3. Press Enter to switch context
4. Status bar updates automatically

### Kubernetes Namespace Selector

**Keybinding**: `prefix + N`

**Requires**: [Kubernetes plugin](Kubernetes) enabled and kubectl installed

Interactive menu to switch namespace in current context.

```
┌─ Select Kubernetes Namespace ────────────────────┐
│                                                   │
│ > default                                        │
│   kube-system                                    │
│   kube-public                                    │
│   app                                            │
│   monitoring                                     │
│   logging                                        │
│                                                   │
└───────────────────────────────────────────────────┘
```

**Features:**
- Lists all namespaces in current context
- Shows current namespace (highlighted)
- Arrow key navigation
- Enter to select, `q` to cancel

**Usage:**
1. Press `prefix + N`
2. Navigate with ↑/↓ arrows
3. Press Enter to switch namespace
4. Status bar updates automatically

### Audio Input Device Selector

**Keybinding**: `prefix + I`

**Requires**: [AudioDevices plugin](AudioDevices) enabled

Interactive menu to select audio input devices (microphones).

```
┌─ Select Audio Input Device ──────────────────────┐
│                                                   │
│ > Fifine K658 Microphone                         │
│   Built-in Microphone                            │
│   USB Headset Mic                                │
│   Bluetooth Mic                                  │
│                                                   │
└───────────────────────────────────────────────────┘
```

**Features:**
- Lists all available input devices
- Shows current device (highlighted)
- Cross-platform support (PulseAudio/PipeWire/macOS)
- Real-time device switching

**Usage:**
1. Press `prefix + I`
2. Navigate with ↑/↓ arrows
3. Press Enter to select device
4. Status bar updates automatically

### Audio Output Device Selector

**Keybinding**: `prefix + O`

**Requires**: [AudioDevices plugin](AudioDevices) enabled

Interactive menu to select audio output devices (speakers/headphones).

```
┌─ Select Audio Output Device ─────────────────────┐
│                                                   │
│ > DX3 Pro+ Headphones                            │
│   Built-in Speakers                              │
│   Bluetooth Headphones                           │
│   HDMI Audio                                     │
│                                                   │
└───────────────────────────────────────────────────┘
```

**Features:**
- Lists all available output devices
- Shows current device (highlighted)
- Cross-platform support (PulseAudio/PipeWire/macOS)
- Real-time device switching

**Usage:**
1. Press `prefix + O`
2. Navigate with ↑/↓ arrows
3. Press Enter to select device
4. Status bar updates automatically

### Microphone Mute Toggle

**Keybinding**: `prefix + m`

**Requires**: [Microphone plugin](Microphone) enabled, PulseAudio/PipeWire (Linux only)

Quick toggle for microphone mute state with visual feedback.

**Features:**
- Instant mute/unmute toggle
- Visual notification in tmux
- Status bar updates automatically
- Cross-platform support (Linux with PulseAudio/PipeWire)

**Usage:**
1. Press `prefix + m`
2. Notification shows current state: "Microphone muted" or "Microphone unmuted"
3. Status bar reflects mute status with different colors and icons

**Configuration:**
```bash
# Change keybinding (default: 'm')
set -g @theme_plugin_microphone_mute_key 'u'

# Disable mute toggle
set -g @theme_plugin_microphone_mute_key ''
```

### Cache Cleaner

**Keybinding**: `prefix + Q` (configurable)

Instantly clear all plugin caches for immediate refresh of all status bar information.

**Features:**
- Clears all plugin caches simultaneously
- Instant refresh of status bar data
- Configurable keybinding via `@theme_plugin_cache_clear_key`
- XDG-compliant cache management
- No confirmation required (immediate action)

**Configuration:**
```bash
# Change cache clear keybinding (default: Q)
set -g @theme_plugin_cache_clear_key 'R'   # Use prefix + R instead
set -g @theme_plugin_cache_clear_key 'C'   # Use prefix + C instead
```

**Usage:**
1. Press `prefix + Q` (or your configured key)
2. All caches cleared instantly
3. Status bar refreshes with latest data
4. Visual confirmation in status line (brief)
## Default Tmux Keybindings

For reference, here are standard tmux keybindings (prefix = `Ctrl+b` by default):

### Windows

| Keybinding | Action |
|------------|--------|
| `prefix + c` | Create new window |
| `prefix + ,` | Rename current window |
| `prefix + &` | Kill current window |
| `prefix + n` | Next window |
| `prefix + p` | Previous window |
| `prefix + 0-9` | Switch to window 0-9 |
| `prefix + w` | List windows |

### Panes

| Keybinding | Action |
|------------|--------|
| `prefix + %` | Split horizontally |
| `prefix + "` | Split vertically |
| `prefix + o` | Switch to next pane |
| `prefix + ;` | Toggle last pane |
| `prefix + x` | Kill current pane |
| `prefix + z` | Toggle pane zoom |
| `prefix + {` | Move pane left |
| `prefix + }` | Move pane right |
| `prefix + ↑↓←→` | Resize pane |

### Sessions

| Keybinding | Action |
|------------|--------|
| `prefix + $` | Rename session |
| `prefix + d` | Detach from session |
| `prefix + (` | Previous session |
| `prefix + )` | Next session |
| `prefix + s` | List sessions |

### Misc

| Keybinding | Action |
|------------|--------|
| `prefix + ?` | List keybindings |
| `prefix + :` | Command prompt |
| `prefix + [` | Enter copy mode |
| `prefix + ]` | Paste buffer |
| `prefix + t` | Show clock |

## Custom Keybindings

### Add Your Own

You can add custom keybindings in your `~/.tmux.conf`:

```bash
# Example: prefix + r to reload config
bind r source-file ~/.tmux.conf \; display "Config reloaded!"

# Example: prefix + h/l for window navigation
bind h previous-window
bind l next-window

# Example: Vim-style pane navigation
bind -n M-h select-pane -L
bind -n M-l select-pane -R
bind -n M-k select-pane -U
bind -n M-j select-pane -D
```

### Overriding Theme Keybindings

Theme keybindings can be overridden:

```bash
# Change options viewer keybinding
unbind ?
bind O run-shell "~/.tmux/plugins/tmux-tokyo-night/src/helpers/options_viewer.sh"

# Change Kubernetes context selector
unbind K
bind k run-shell "~/.tmux/plugins/tmux-tokyo-night/src/helpers/k8s_context_selector.sh"
```

## Tips

1. **Learn gradually**: Start with basic bindings, add more as needed
2. **Customize prefix**: Many users change prefix from `Ctrl+b` to `Ctrl+a`:
   ```bash
   unbind C-b
   set -g prefix C-a
   bind C-a send-prefix
   ```
3. **Mouse support**: Enable mouse for clicking/scrolling:
   ```bash
   set -g mouse on
   ```
4. **Cheat sheet**: Keep the keybindings viewer (`prefix + B`) handy
5. **Muscle memory**: Use keybindings regularly to build muscle memory

## Troubleshooting

### Keybinding not working

1. **Check prefix**: Ensure you're pressing prefix first
2. **List bindings**: Use `tmux list-keys` to verify
3. **Conflicts**: Check for conflicting bindings
4. **Reload config**: `tmux source ~/.tmux.conf`

### Interactive viewers not showing

1. **Verify files exist**:
   ```bash
   ls ~/.tmux/plugins/tmux-tokyo-night/src/helpers/
   ```
2. **Check permissions**: Ensure scripts are executable
3. **Test directly**:
   ```bash
   ~/.tmux/plugins/tmux-tokyo-night/src/helpers/options_viewer.sh
   ```

## Related

- [Kubernetes Plugin](Kubernetes) - K8s integration details
- [Global Configuration](Global-Configuration) - Theme settings
- [Quick Start](Quick-Start) - Basic setup
