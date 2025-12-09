# Datetime Plugin

Display current date and time in your status bar with customizable formatting.

## Overview

The datetime plugin shows the current date and time using either predefined formats or custom strftime format strings. It's one of the most commonly used plugins and updates continuously.

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_datetime_icon` | `` | Default icon |
| `@powerkit_plugin_datetime_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_datetime_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_datetime_format` | `datetime` | Predefined format or custom strftime |
| `@powerkit_plugin_datetime_timezone` | ` ` | Secondary timezone (e.g., `America/New_York`) |
| `@powerkit_plugin_datetime_show_week` | `false` | Show week number |
| `@powerkit_plugin_datetime_separator` | ` ` (space) | Separator between elements |

**Predefined formats:** `time`, `time-seconds`, `time-12h`, `time-12h-seconds`, `date`, `date-us`, `date-full`, `date-full-us`, `date-iso`, `datetime`, `datetime-us`, `weekday`, `weekday-full`, `full`, `full-date`, `iso`

## Configuration Examples

### Basic Setup

```bash
set -g @powerkit_plugins 'datetime'
```

### Predefined Formats

```bash
# Time only (24h)
set -g @powerkit_plugin_datetime_format 'time'

# Time with seconds
set -g @powerkit_plugin_datetime_format 'time-seconds'

# 12-hour format
set -g @powerkit_plugin_datetime_format 'time-12h'

# Date and time (US format)
set -g @powerkit_plugin_datetime_format 'datetime-us'

# ISO 8601 format
set -g @powerkit_plugin_datetime_format 'iso'
```

### Custom Format (strftime)

```bash
# Custom format: "Apr 15 14:30"
set -g @powerkit_plugin_datetime_format '%b %d %H:%M'

# 24-hour with seconds
set -g @powerkit_plugin_datetime_format '%Y-%m-%d %H:%M:%S'

# 12-hour with AM/PM
set -g @powerkit_plugin_datetime_format '%I:%M %p'

# Full date
set -g @powerkit_plugin_datetime_format '%A, %B %d, %Y %H:%M'
```

### Show Week Number

```bash
set -g @powerkit_plugin_datetime_show_week 'true'
```

### Secondary Timezone

```bash
# Show additional timezone
set -g @powerkit_plugin_datetime_timezone 'America/New_York'
```

### Custom Icon

```bash
set -g @powerkit_plugin_datetime_icon '󰥔'
```

### Accent Color

Change the accent color:

```bash
# Default: cyan
set -g @powerkit_plugin_datetime_accent_color 'info'

# Other colors: red, green, yellow, blue, magenta, white
set -g @powerkit_plugin_datetime_accent_color 'primary'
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
set -g @powerkit_plugin_datetime_format '%H:%M'
# Output: 14:30
```

### Standard
```bash
set -g @powerkit_plugin_datetime_format '%b %d %H:%M'
# Output: Apr 15 14:30
```

### Detailed
```bash
set -g @powerkit_plugin_datetime_format '%a %b %d %H:%M:%S'
# Output: Mon Apr 15 14:30:45
```

### US Format
```bash
set -g @powerkit_plugin_datetime_format '%m/%d/%Y %I:%M %p'
# Output: 04/15/2024 02:30 PM
```

### ISO 8601
```bash
set -g @powerkit_plugin_datetime_format '%Y-%m-%dT%H:%M:%S%z'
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
set -g @powerkit_plugins 'datetime,battery,cpu'

# Custom format: "Mon Apr 15 02:30 PM"
set -g @powerkit_plugin_datetime_format '%a %b %d %I:%M %p'

# Custom icon
set -g @powerkit_plugin_datetime_icon '󰥔 '

# Blue accent color
set -g @powerkit_plugin_datetime_accent_color 'primary'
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
