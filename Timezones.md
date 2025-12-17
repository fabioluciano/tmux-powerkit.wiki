# Timezones Plugin

Display time in multiple time zones simultaneously.

## Overview

The Timezones plugin shows the current time in one or more time zones, ideal for remote teams.

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_timezones_icon` | `` | Icon for the plugin |
| `@powerkit_plugin_timezones_zones` | `""` | Comma-separated list of time zones |
| `@powerkit_plugin_timezones_format` | `%H:%M` | Time format (strftime) |
| `@powerkit_plugin_timezones_separator` | ` \| ` | Separator between zones |
| `@powerkit_plugin_timezones_show_label` | `true` | Show abbreviated labels |

## Timezone Format

Use standard [IANA timezone names](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) for the `zones` option:

| Region | Example Timezones |
|--------|-------------------|
| Americas | `America/New_York`, `America/Los_Angeles`, `America/Chicago`, `America/Sao_Paulo` |
| Europe | `Europe/London`, `Europe/Paris`, `Europe/Berlin`, `Europe/Moscow` |
| Asia | `Asia/Tokyo`, `Asia/Shanghai`, `Asia/Singapore`, `Asia/Dubai`, `Asia/Kolkata` |
| Oceania | `Australia/Sydney`, `Pacific/Auckland` |
| Universal | `UTC`, `GMT` |

## Usage Examples

### Two Time Zones

```bash
set -g @powerkit_plugin_timezones_zones "America/New_York,America/Los_Angeles"
# Shows: NEW 14:30 | LOS 11:30
```

### International Team

```bash
set -g @powerkit_plugin_timezones_zones "Europe/London,America/New_York,Asia/Tokyo"
# Shows: LON 19:30 | NEW 14:30 | TOK 04:30
```

### 12-hour Format

```bash
set -g @powerkit_plugin_timezones_format "%I:%M%p"
# Shows: NEW 02:30PM | LOS 11:30AM
```

### Without Labels

```bash
set -g @powerkit_plugin_timezones_show_label "false"
set -g @powerkit_plugin_timezones_zones "America/New_York,Europe/London"
# Shows: 14:30 | 19:30
```

### Custom Separator

```bash
set -g @powerkit_plugin_timezones_separator " • "
set -g @powerkit_plugin_timezones_zones "America/New_York,Europe/Paris,Asia/Tokyo"
# Shows: NEW 14:30 • PAR 20:30 • TOK 04:30
```

## Label Format

When `show_label` is enabled, the plugin displays the first 3 characters of the city name in uppercase:

| Timezone | Label |
|----------|-------|
| `America/New_York` | `NEW` |
| `America/Los_Angeles` | `LOS` |
| `Europe/London` | `LON` |
| `Asia/Tokyo` | `TOK` |
| `America/Sao_Paulo` | `SAO` |
