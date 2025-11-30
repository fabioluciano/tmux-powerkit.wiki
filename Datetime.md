# Datetime Plugin

Display current date and time in your status bar with customizable formatting.

## Overview

The datetime plugin shows the current date and time using strftime format strings. It's one of the most commonly used plugins and updates continuously.

## Configuration

### Basic Setup

```bash
set -g @theme_plugins 'datetime'
```

### Custom Format

Customize the date/time display format:

```bash
# Default format: "Apr 15 14:30"
set -g @theme_plugin_datetime_format '%b %d %H:%M'

# 24-hour format with seconds
set -g @theme_plugin_datetime_format '%Y-%m-%d %H:%M:%S'

# 12-hour format with AM/PM
set -g @theme_plugin_datetime_format '%b %d %I:%M %p'

# Day of week included
set -g @theme_plugin_datetime_format '%a %b %d %H:%M'

# Full date
set -g @theme_plugin_datetime_format '%A, %B %d, %Y %H:%M'
```

### Icon

Customize the datetime icon:

```bash
# Default
set -g @theme_plugin_datetime_icon ' '

# Alternative icons
set -g @theme_plugin_datetime_icon '󰥔 '
set -g @theme_plugin_datetime_icon ' '
set -g @theme_plugin_datetime_icon '🕐 '
```

### Accent Color

Change the accent color:

```bash
# Default: cyan
set -g @theme_plugin_datetime_accent_color 'cyan'

# Other colors: red, green, yellow, blue, magenta, white
set -g @theme_plugin_datetime_accent_color 'blue'
```

## Format Specifiers

Common strftime format codes:

| Code | Description | Example |
|------|-------------|---------|
| `%Y` | Year (4 digits) | 2024 |
| `%y` | Year (2 digits) | 24 |
| `%m` | Month (01-12) | 04 |
| `%B` | Month name (full) | April |
| `%b` | Month name (short) | Apr |
| `%d` | Day of month (01-31) | 15 |
| `%A` | Weekday (full) | Monday |
| `%a` | Weekday (short) | Mon |
| `%H` | Hour 24h (00-23) | 14 |
| `%I` | Hour 12h (01-12) | 02 |
| `%M` | Minute (00-59) | 30 |
| `%S` | Second (00-59) | 45 |
| `%p` | AM/PM | PM |
| `%Z` | Timezone | UTC |

## Examples

### Minimal
```bash
set -g @theme_plugin_datetime_format '%H:%M'
# Output: 14:30
```

### Standard
```bash
set -g @theme_plugin_datetime_format '%b %d %H:%M'
# Output: Apr 15 14:30
```

### Detailed
```bash
set -g @theme_plugin_datetime_format '%a %b %d %H:%M:%S'
# Output: Mon Apr 15 14:30:45
```

### US Format
```bash
set -g @theme_plugin_datetime_format '%m/%d/%Y %I:%M %p'
# Output: 04/15/2024 02:30 PM
```

### ISO 8601
```bash
set -g @theme_plugin_datetime_format '%Y-%m-%dT%H:%M:%S%z'
# Output: 2024-04-15T14:30:45+0000
```

## Platform Support

| Platform | Status | Notes |
|----------|--------|-------|
| macOS | ✅ Full | Native strftime support |
| Linux | ✅ Full | Native strftime support |
| BSD | ✅ Full | Native strftime support |
| Windows (WSL) | ✅ Full | Works via WSL |

## Performance

- **Update frequency**: Uses tmux's built-in `status-interval` (default: 2 seconds)
- **Cache**: Not cached (built-in tmux function)
- **CPU impact**: Negligible (native tmux command)

## Complete Example

```bash
# Enable datetime plugin
set -g @theme_plugins 'datetime,battery,cpu'

# Custom format: "Mon Apr 15 02:30 PM"
set -g @theme_plugin_datetime_format '%a %b %d %I:%M %p'

# Custom icon
set -g @theme_plugin_datetime_icon '󰥔 '

# Blue accent color
set -g @theme_plugin_datetime_accent_color 'blue'
```

## Tips

1. **Keep it concise**: Long formats take up valuable status bar space
2. **Consider context**: Include date if you leave tmux sessions open for days
3. **Timezone aware**: Add `%Z` if you work across timezones
4. **Test formats**: Changes apply immediately with `tmux source ~/.tmux.conf`

## Related

- [Quick Start](Quick-Start) - Get started with basic configuration
- [Global Configuration](Global-Configuration) - Configure status bar layout
- [Weather Plugin](Weather) - Display weather alongside datetime
