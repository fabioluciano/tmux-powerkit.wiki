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

## Timezone Aliases

For convenience, the plugin provides short aliases for common time zones. You can use either the alias or the full IANA timezone name.

### Americas

| Alias | Timezone |
|-------|----------|
| `nyc` | America/New_York |
| `la` | America/Los_Angeles |
| `chicago` | America/Chicago |
| `denver` | America/Denver |
| `saopaulo` | America/Sao_Paulo |

### Europe

| Alias | Timezone |
|-------|----------|
| `london` | Europe/London |
| `paris` | Europe/Paris |
| `berlin` | Europe/Berlin |
| `moscow` | Europe/Moscow |

### Asia

| Alias | Timezone |
|-------|----------|
| `tokyo` | Asia/Tokyo |
| `shanghai` | Asia/Shanghai |
| `beijing` | Asia/Shanghai |
| `singapore` | Asia/Singapore |
| `dubai` | Asia/Dubai |
| `mumbai` | Asia/Kolkata |
| `delhi` | Asia/Kolkata |

### Oceania

| Alias | Timezone |
|-------|----------|
| `sydney` | Australia/Sydney |

### Universal

| Alias | Timezone |
|-------|----------|
| `utc` | UTC |
| `gmt` | GMT |

> **Note:** You can also use any valid [IANA timezone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) directly (e.g., `Europe/Amsterdam`, `Asia/Seoul`).

## Usage Examples

### Two Time Zones

```bash
set -g @powerkit_plugin_timezones_zones "nyc,la"
# Shows: NYC 14:30 | LA 11:30
```

### International Team

```bash
set -g @powerkit_plugin_timezones_zones "london,nyc,tokyo"
```

### 12-hour Format

```bash
set -g @powerkit_plugin_timezones_format "%I:%M%p"
```
