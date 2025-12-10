# External Plugins Integration

PowerKit allows you to integrate external tmux plugins (like `tmux-cpu`, `tmux-ping`, etc.) with PowerKit's styling system. This provides a consistent look while leveraging functionality from other plugins.

## Syntax

```
external("icon"|"content"|"accent"|"accent_icon"|"ttl")
```

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `icon` | Yes | - | Icon to display (Nerd Font icon) |
| `content` | Yes | - | Shell command `$(cmd)` or `#(cmd)` to execute |
| `accent` | No | `secondary` | Background color for content area |
| `accent_icon` | No | `active` | Background color for icon area |
| `ttl` | No | `0` | Cache duration in seconds (0 = no cache) |

## Basic Usage

### Simple External Plugin

```bash
set -g @powerkit_plugins 'cpu,memory,external("󰍛"|"$(~/.config/tmux/plugins/tmux-cpu/scripts/ram_percentage.sh)")'
```

### With Custom Colors

```bash
set -g @powerkit_plugins 'external("󰍛"|"$(~/.config/tmux/plugins/tmux-cpu/scripts/ram_percentage.sh)"|"warning"|"warning-strong")'
```

### With Cache (TTL)

For scripts that are expensive to run, use TTL to cache results:

```bash
# Cache for 30 seconds
set -g @powerkit_plugins 'external("󰛳"|"$(ping -c1 8.8.8.8 | grep time= | cut -d= -f4)"|"info"|"info"|"30")'
```

## Command Formats

PowerKit supports two command formats:

### Bash Style `$(command)`

```bash
external("󰍛"|"$(~/.config/tmux/plugins/tmux-cpu/scripts/ram_percentage.sh)")
```

### Tmux Style `#(command)`

```bash
external("󰍛"|"#(~/.config/tmux/plugins/tmux-cpu/scripts/ram_percentage.sh)")
```

## Integration Examples

### tmux-cpu Plugin

```bash
# RAM usage with warning colors
external("󰍛"|"$(~/.config/tmux/plugins/tmux-cpu/scripts/ram_percentage.sh)"|"warning"|"warning-strong"|"5")

# CPU usage
external(""|"$(~/.config/tmux/plugins/tmux-cpu/scripts/cpu_percentage.sh)"|"info"|"info"|"3")
```

### tmux-ping Plugin

```bash
# Network latency with error colors for visibility
external("󰛳"|"$(~/.config/tmux/plugins/tmux-ping/scripts/ping_status.sh)"|"error"|"error-strong"|"10")
```

### Custom Scripts

```bash
# Docker container count
external("󰡨"|"$(docker ps -q | wc -l | xargs echo 'containers:')"|"info"|"info"|"30")

# Git branch (if not using built-in git plugin)
external(""|"$(git branch --show-current 2>/dev/null || echo 'N/A')"|"success"|"success"|"5")
```

## Color Reference

You can use any theme color name:

| Color Name | Description |
|------------|-------------|
| `primary` | Primary accent |
| `secondary` | Secondary/muted |
| `accent` | Theme accent |
| `success` | Green/success state |
| `warning` | Yellow/warning state |
| `error` | Red/error state |
| `info` | Blue/info state |
| `active` | Active state |
| `disabled` | Disabled/inactive |

Strong variants: `success-strong`, `warning-strong`, `error-strong`, `info-subtle`

## Performance Tips

### Use TTL for Expensive Commands

```bash
# Network calls should always have TTL
external("󰖩"|"$(curl -s ifconfig.me)"|"info"|"info"|"300")  # 5 minutes

# Local commands can have shorter TTL
external("󰍛"|"$(free -m | awk '/Mem:/ {print $3}')"|"info"|"info"|"5")
```

### Avoid Blocking Commands

Commands that take too long will slow down your status bar. Always:
1. Use timeout for network commands
2. Set appropriate TTL values
3. Test commands manually first

```bash
# Good: with timeout and TTL
external("󰛳"|"$(timeout 2 ping -c1 8.8.8.8 2>/dev/null | grep time= | cut -d= -f4 || echo 'N/A')"|"info"|"info"|"10")
```

## Limitations

1. **No tmux format strings**: `#{variable}` from other plugins won't work because tmux interpolates them before PowerKit can process them.

2. **Commands must return text**: The command output is displayed as-is in the status bar.

3. **Single line output**: Only the first line of command output is used.

## Troubleshooting

### Plugin Not Showing

1. Test the command directly:
   ```bash
   ~/.config/tmux/plugins/tmux-cpu/scripts/ram_percentage.sh
   ```

2. Check if the script is executable:
   ```bash
   chmod +x ~/.config/tmux/plugins/tmux-cpu/scripts/ram_percentage.sh
   ```

### Cache Not Working

1. Verify TTL is a number (in seconds)
2. Check cache directory exists: `~/.cache/tmux-powerkit/`

### Colors Wrong

1. Use theme color names, not hex values
2. Check available colors in your theme

## See Also

- [Plugin System Overview](Plugin-System-Overview)
- [Performance & Caching](Performance-Caching)
- [Custom Colors & Theming](Custom-Colors-Theming)
