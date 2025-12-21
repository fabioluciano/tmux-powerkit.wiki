# Weather Plugin

Display current weather conditions and temperature in your status bar.

## Overview

The weather plugin fetches real-time weather data from wttr.in and displays temperature and conditions. Great for keeping an eye on the weather without leaving your terminal.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `curl` | Yes | HTTP client for API requests |
| `jq` | No | JSON processor for parsing (optional, falls back to grep) |

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_weather_icon` | `` | Default icon |
| `@powerkit_plugin_weather_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_weather_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_weather_location` | ` ` | Location (auto-detect if empty) |
| `@powerkit_plugin_weather_unit` | ` ` | Unit: `m` (metric), `u` (USCS), `M` (metric m/s) |
| `@powerkit_plugin_weather_format` | `compact` | Predefined or custom wttr.in format |
| `@powerkit_plugin_weather_cache_ttl` | `900` | Cache time in seconds (15 min) |
| `@powerkit_plugin_weather_icon_mode` | `dynamic` | Icon mode: `static` (use configured icon) or `dynamic` (use wttr condition symbol `%c` automatically) |

**Predefined formats:** `compact` (`25° ☀️`), `full` (`25°C ☀️ H:73%`), `minimal` (`25°`), `detailed` (`São Paulo: 25°C ☀️`)

**Custom format placeholders:** `%t` (temp), `%c` (condition icon), `%h` (humidity), `%w` (wind), `%l` (location), `%C` (condition text), `%p` (precipitation)

## Configuration Examples

### Basic Setup

```bash
set -g @powerkit_plugins 'weather'

# Set your location (REQUIRED)
set -g @powerkit_plugin_weather_location 'New York'
```

### Location Formats

```bash
# City name
set -g @powerkit_plugin_weather_location 'London'

# City, Country
set -g @powerkit_plugin_weather_location 'Tokyo,Japan'

# ZIP code (US)
set -g @powerkit_plugin_weather_location '10001'

# Airport code
set -g @powerkit_plugin_weather_location 'JFK'

# Latitude,Longitude
set -g @powerkit_plugin_weather_location '40.7128,-74.0060'
```

### Weather Units

```bash
# Metric (Celsius, km/h)
set -g @powerkit_plugin_weather_unit 'm'

# US Customary (Fahrenheit, mph)
set -g @powerkit_plugin_weather_unit 'u'

# Metric with m/s for wind
set -g @powerkit_plugin_weather_unit 'M'
```

### Display Formats

```bash
# Compact (default): "25° ☀️"
set -g @powerkit_plugin_weather_format 'compact'

# Full: "25°C ☀️ H:73%"
set -g @powerkit_plugin_weather_format 'full'

# Minimal: "25°"
set -g @powerkit_plugin_weather_format 'minimal'

# Detailed: "New York: 25°C ☀️"
set -g @powerkit_plugin_weather_format 'detailed'

# Custom: "%t %c"
set -g @powerkit_plugin_weather_format '%t %c'
```

### Dynamic Icon

Dynamic mode uses the condition symbol (`%c`) from wttr as the plugin icon. It is independent of your text format:

```bash
# Enable dynamic icon
set -g @powerkit_plugin_weather_icon_mode 'dynamic'

# (Optional) include %c in the text format to avoid an extra lookup
set -g @powerkit_plugin_weather_format '%t %c'
```

If `%c` is not in your format, the plugin fetches the symbol directly from wttr and uses the emoji as the icon.

### Update Frequency

```bash
# More frequent updates (10 minutes)
set -g @powerkit_plugin_weather_cache_ttl 600

# Less frequent (30 minutes - reduces API calls)
set -g @powerkit_plugin_weather_cache_ttl 1800
```

# Other colors: red, green, yellow, blue, magenta, white
set -g @powerkit_plugin_weather_accent_color 'primary'
```

### Cache TTL

Adjust update frequency:

```bash
# Default: 900 seconds (15 minutes)
set -g @powerkit_plugin_weather_cache_ttl 900

# More frequent updates (10 minutes)
set -g @powerkit_plugin_weather_cache_ttl 600

# Less frequent (30 minutes - reduces API calls)
set -g @powerkit_plugin_weather_cache_ttl 1800
```

### Temperature Units

Choose temperature display units:

```bash
# Celsius (default)
set -g @powerkit_plugin_weather_units 'c'

# Fahrenheit
set -g @powerkit_plugin_weather_units 'f'

# Kelvin
set -g @powerkit_plugin_weather_units 'k'
```

## Output Format

Displays weather condition and temperature:

```
 ☀️ 72°F      # Sunny, 72°F
 ⛅ 18°C      # Partly cloudy, 18°C
 🌧 15°C      # Rainy, 15°C
 ❄️ -5°C      # Snowy, -5°C
```

## Weather Icons

The API returns various weather condition icons:

| Icon | Condition |
|------|-----------|
| ☀️ | Clear/Sunny |
| ⛅ | Partly cloudy |
| ☁️ | Cloudy |
| 🌧 | Rain |
| ⛈️ | Thunderstorm |
| ❄️ | Snow |
| 🌫 | Fog |
| 💨 | Windy |

## Platform Support

| Platform | Status | Requirements |
|----------|--------|--------------|
| macOS | ✅ Full | `curl` installed |
| Linux | ✅ Full | `curl` installed |
| BSD | ✅ Full | `curl` installed |
| Windows (WSL) | ✅ Full | `curl` installed in WSL |

**Internet Required**: This plugin needs an active internet connection to fetch weather data.

## API Details

- **Service**: [wttr.in](https://wttr.in)
- **Rate Limits**: Unlimited for reasonable use
- **Privacy**: No API key required
- **Format**: Plain text output

## Complete Example

```bash
# Enable weather plugin
set -g @powerkit_plugins 'datetime,weather,battery'

# Set location to San Francisco
set -g @powerkit_plugin_weather_location 'San Francisco'

# Fahrenheit units
set -g @powerkit_plugin_weather_units 'f'

# Custom weather icon
set -g @powerkit_plugin_weather_icon '🌤 '

# Blue accent color
set -g @powerkit_plugin_weather_accent_color 'primary'

# Update every 20 minutes
set -g @powerkit_plugin_weather_cache_ttl 1200
```

## Location Formats

### By City Name
```bash
set -g @powerkit_plugin_weather_location 'Paris'
set -g @powerkit_plugin_weather_location 'Los Angeles'
set -g @powerkit_plugin_weather_location 'São Paulo'
```

### By City, Country
More accurate for common city names:
```bash
set -g @powerkit_plugin_weather_location 'Paris,France'
set -g @powerkit_plugin_weather_location 'London,UK'
set -g @powerkit_plugin_weather_location 'Portland,Maine,US'
```

### By Coordinates
Most precise:
```bash
set -g @powerkit_plugin_weather_location '40.7128,-74.0060'  # NYC
set -g @powerkit_plugin_weather_location '51.5074,-0.1278'   # London
```

### By Airport Code
```bash
set -g @powerkit_plugin_weather_location 'LAX'  # Los Angeles
set -g @powerkit_plugin_weather_location 'LHR'  # London Heathrow
```

## Troubleshooting

### Weather not showing

1. **Check internet connection**:
   ```bash
   curl wttr.in/London?format=3
   ```

2. **Verify location setting**:
   ```bash
   tmux show-options -g | grep weather_location
   ```

3. **Test plugin directly**:
   ```bash
   ~/.tmux/plugins/tmux-powerkit/src/plugin/weather.sh
   ```

4. **Check curl installed**:
   ```bash
   which curl
   ```

### Wrong location

- **Be specific**: Use "City,Country" format for accuracy
- **Check spelling**: Ensure location name is correct
- **Try coordinates**: Use lat,long for exact location

### Slow updates

- **Cache TTL**: Weather updates only as often as `cache_ttl` allows
- **API response**: wttr.in might be slow; wait for cache to refresh
- **Network issues**: Check internet connection stability

### Temperature units not changing

- Ensure you set `weather_units` to 'c', 'f', or 'k'
- Reload tmux: `tmux source ~/.tmux.conf`
- Clear cache by waiting for `cache_ttl` to expire

## Performance

- **Update frequency**: Configurable via `cache_ttl` (default: 15 minutes)
- **Cache**: Heavily cached to minimize API calls and network usage
- **Network impact**: Minimal (one API call per cache interval)
- **API limits**: wttr.in has no strict rate limits for reasonable use

## Privacy Considerations

- **No API key**: wttr.in doesn't require authentication
- **Location**: Your location is sent to wttr.in servers
- **IP address**: Your IP is visible to wttr.in (like any HTTP request)
- **Alternative**: Use city names instead of precise coordinates for privacy

## Tips

1. **Reasonable cache**: 15-30 minutes is ideal - weather doesn't change rapidly
2. **Specific locations**: Use "City,Country" to avoid ambiguity
3. **API courtesy**: Don't set cache_ttl below 5 minutes to avoid excessive requests
4. **Network dependency**: Weather won't show if offline (gracefully hidden)
5. **Timezone aware**: Weather is for your specified location, not your system timezone

## Related

- [Datetime Plugin](Datetime) - Display current date and time
- [Network Plugin](Network) - Monitor network usage
- [External IP Plugin](External_IP) - Display public IP address
- [Performance & Caching](Performance-Caching) - Optimize cache settings
