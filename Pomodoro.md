# Pomodoro Plugin

Track productivity with the Pomodoro Technique directly in your tmux status bar.

## Basic Usage

```bash
set -g @powerkit_plugins 'pomodoro'
```

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_pomodoro_icon` | `` | Default icon |
| `@powerkit_plugin_pomodoro_icon_work` | `` | Icon during work sessions |
| `@powerkit_plugin_pomodoro_icon_break` | `` | Icon during breaks |
| `@powerkit_plugin_pomodoro_work_duration` | `25` | Work session duration (minutes) |
| `@powerkit_plugin_pomodoro_short_break` | `5` | Short break duration (minutes) |
| `@powerkit_plugin_pomodoro_long_break` | `15` | Long break duration (minutes) |
| `@powerkit_plugin_pomodoro_sessions_before_long` | `4` | Sessions before long break |
| `@powerkit_plugin_pomodoro_show_sessions` | `true` | Show completed session count |

## Color Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_pomodoro_work_accent_color` | `error` | Work session accent color |
| `@powerkit_plugin_pomodoro_work_accent_color_icon` | `error-strong` | Work session icon color |
| `@powerkit_plugin_pomodoro_break_accent_color` | `success` | Break session accent color |
| `@powerkit_plugin_pomodoro_break_accent_color_icon` | `success-strong` | Break session icon color |

## Keybinding Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_pomodoro_toggle_key` | `C-p` | Toggle timer (start/stop) |
| `@powerkit_plugin_pomodoro_start_key` | `` | Start work session |
| `@powerkit_plugin_pomodoro_stop_key` | `` | Stop/reset timer |
| `@powerkit_plugin_pomodoro_skip_key` | `` | Skip to next phase |

## Configuration Examples

### Standard Pomodoro Setup

```bash
set -g @powerkit_plugin_pomodoro_work_duration '25'
set -g @powerkit_plugin_pomodoro_short_break '5'
set -g @powerkit_plugin_pomodoro_long_break '15'
set -g @powerkit_plugin_pomodoro_sessions_before_long '4'
```

### Custom Work Duration (52/17 Method)

```bash
# 52 minutes work, 17 minutes break
set -g @powerkit_plugin_pomodoro_work_duration '52'
set -g @powerkit_plugin_pomodoro_short_break '17'
set -g @powerkit_plugin_pomodoro_long_break '30'
```

### Custom Keybindings

```bash
set -g @powerkit_plugin_pomodoro_toggle_key 'C-p'
set -g @powerkit_plugin_pomodoro_start_key 'C-S-p'
set -g @powerkit_plugin_pomodoro_stop_key 'M-p'
set -g @powerkit_plugin_pomodoro_skip_key 'C-M-p'
```

### Hide Session Count

```bash
set -g @powerkit_plugin_pomodoro_show_sessions 'false'
```

## Timer States

The plugin displays different states with distinct colors:

| State | Color | Description |
|-------|-------|-------------|
| **Work** | Red/Error | Active work session with countdown |
| **Short Break** | Green/Success | Short break after work session |
| **Long Break** | Green/Success | Long break after N sessions |
| **Idle** | Hidden | Timer not running |

## Display Format

When active, the plugin shows:
- Countdown timer in `MM:SS` format
- Session count (if enabled): `12:34 #3`
- Appropriate icon based on work/break state

## CLI Interface

The helper script can be called directly for advanced usage:

```bash
# Toggle timer (start if idle, stop if running)
bash ~/.config/tmux/plugins/tmux-powerkit/src/helpers/pomodoro_timer.sh toggle

# Start work session
bash ~/.config/tmux/plugins/tmux-powerkit/src/helpers/pomodoro_timer.sh start

# Stop/reset timer
bash ~/.config/tmux/plugins/tmux-powerkit/src/helpers/pomodoro_timer.sh stop

# Skip to next phase
bash ~/.config/tmux/plugins/tmux-powerkit/src/helpers/pomodoro_timer.sh skip
```

## Notifications

The plugin displays tmux messages at phase transitions:
- "Pomodoro: Work session complete! Take a break."
- "Pomodoro: Break over! Ready for next session."

## Platform Support

| Platform | Support |
|----------|---------|
| Linux | ✅ |
| macOS | ✅ |
| WSL | ✅ |

## All Options

| Option | Default | Description |
|--------|---------|-------------|
| `icon` | `` | Default icon |
| `icon_work` | `` | Work session icon |
| `icon_break` | `` | Break session icon |
| `work_duration` | `25` | Work duration (minutes) |
| `short_break` | `5` | Short break (minutes) |
| `long_break` | `15` | Long break (minutes) |
| `sessions_before_long` | `4` | Sessions before long break |
| `show_sessions` | `true` | Show session count |
| `work_accent_color` | `error` | Work background color |
| `work_accent_color_icon` | `error-strong` | Work icon color |
| `break_accent_color` | `success` | Break background color |
| `break_accent_color_icon` | `success-strong` | Break icon color |
| `toggle_key` | `C-p` | Toggle keybinding |
| `start_key` | `` | Start keybinding |
| `stop_key` | `` | Stop keybinding |
| `skip_key` | `` | Skip keybinding |
