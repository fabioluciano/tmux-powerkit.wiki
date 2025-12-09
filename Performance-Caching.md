# Performance & Caching

PowerKit is optimized for performance with intelligent caching. This guide explains how to tune performance for your setup.

## Caching System

### How Caching Works

1. Plugins compute their output (CPU usage, git branch, etc.)
2. Results are stored in cache files with timestamps
3. Subsequent calls return cached value if TTL hasn't expired
4. After TTL expires, plugin recomputes and updates cache

**Cache location:** `~/.cache/tmux-powerkit/` (or `$XDG_CACHE_HOME/tmux-powerkit/`)

### Cache TTL (Time To Live)

Each plugin has a configurable TTL in seconds:

```bash
# CPU updates every 3 seconds
set -g @powerkit_plugin_cpu_cache_ttl '3'

# Weather updates every 15 minutes
set -g @powerkit_plugin_weather_cache_ttl '900'
```

### Default TTLs

| Plugin | Default TTL | Reason |
|--------|-------------|--------|
| `camera` | 1s | Privacy-sensitive, needs quick detection |
| `microphone` | 1s | Privacy-sensitive |
| `smartkey` | 1s | Security-sensitive |
| `nowplaying` | 3s | User expects quick updates |
| `cpu` | 3s | Fast-changing metric |
| `volume` | 3s | User changes frequently |
| `brightness` | 4s | Changes less frequently |
| `network` | 4s | Bandwidth monitoring |
| `memory` | 5s | Changes moderately |
| `git` | 5s | Branch changes occasionally |
| `loadavg` | 8s | Changes slowly |
| `audiodevices` | 8s | Devices change rarely |
| `temperature` | 10s | Changes slowly |
| `wifi` | 15s | Connection stable |
| `vpn` | 15s | Connection stable |
| `bluetooth` | 20s | Devices stable |
| `battery` | 45s | Changes very slowly |
| `kubernetes` | 45s | Context changes rarely |
| `disk` | 60s | Changes very slowly |
| `cloud` | 60s | Context changes rarely |
| `external_ip` | 300s | Changes rarely |
| `uptime` | 300s | Changes very slowly |
| `weather` | 900s | API rate limiting |
| `packages` | 3600s | Updates are rare |

## Tuning Performance

### Reduce Update Frequency

For low-power or remote systems:

```bash
# Increase status interval
set -g @powerkit_status_interval '10'

# Increase cache TTLs
set -g @powerkit_plugin_cpu_cache_ttl '10'
set -g @powerkit_plugin_memory_cache_ttl '15'
set -g @powerkit_plugin_network_cache_ttl '10'
```

### Increase Responsiveness

For fast systems with many cores:

```bash
# Decrease status interval
set -g @powerkit_status_interval '2'

# Decrease cache TTLs
set -g @powerkit_plugin_cpu_cache_ttl '1'
set -g @powerkit_plugin_memory_cache_ttl '2'
set -g @powerkit_plugin_nowplaying_cache_ttl '1'
```

### Minimize Plugin Count

Each plugin adds some overhead. Enable only what you need:

```bash
# Minimal set for low-power systems
set -g @powerkit_plugins 'datetime,battery'

# Standard set
set -g @powerkit_plugins 'datetime,cpu,memory,git,battery'

# Power user (more overhead)
set -g @powerkit_plugins 'datetime,cpu,memory,disk,network,git,kubernetes,cloud,battery,wifi,vpn'
```

## Clearing Cache

### Manual Clear (`prefix + Q`)

Press `prefix + Q` to clear all plugin caches:
- Forces immediate refresh
- Useful after system changes
- Helpful for troubleshooting

### Automatic Clear

Cache is automatically cleared:
- When ttmux restarts
- When plugin configuration changes
- After cache directory cleanup

### Clearing from Terminal

```bash
# Clear all PowerKit caches
rm -rf ~/.cache/tmux-powerkit/*

# Clear specific plugin cache
rm ~/.cache/tmux-powerkit/cpu
```

## Performance Tips

### 1. Disable Unused Plugins

```bash
# Only enable what you use
set -g @powerkit_plugins 'datetime,cpu,memory,git'
```

### 2. Increase TTL for Slow-Changing Data

```bash
# Weather doesn't change every second
set -g @powerkit_plugin_weather_cache_ttl '1800'  # 30 minutes

# Battery changes slowly
set -g @powerkit_plugin_battery_cache_ttl '60'  # 1 minute
```

### 3. Use Show Conditions

Some plugins can be hidden when not relevant:

```bash
# Only show camera when active
set -g @powerkit_plugin_camera_show_when_inactive 'false'

# Only show smartkey when waiting
set -g @powerkit_plugin_smartkey_show_when_inactive 'false'

# Only show VPN when connected
set -g @powerkit_plugin_vpn_show_when_disconnected 'false'
```

### 4. Reduce Status Bar Length

Shorter strings = faster rendering:

```bash
# Shorter hostname
set -g @powerkit_plugin_hostname_format 'short'

# Shorter datetime
set -g @powerkit_plugin_datetime_format 'time'

# Shorter kubernetes
set -g @powerkit_plugin_kubernetes_show_namespace 'false'
```

### 5. Disable Expensive Features

Some features are computationally expensive:

```bash
# Disable bluetooth battery (requires extra calls)
set -g @powerkit_plugin_bluetooth_show_battery 'false'

# Disable wifi signal strength
set -g @powerkit_plugin_wifi_show_signal 'false'

# Use connectivity display mode for kubernetes (cheaper than always)
set -g @powerkit_plugin_kubernetes_display_mode 'connected'
```

## Monitoring Performance

### Check Cache Status

```bash
# List cache files and ages
ls -la ~/.cache/tmux-powerkit/
```

### Profile Plugin Execution

```bash
# Time a specific plugin
time ~/.tmux/plugins/tmux-powerkit/src/plugin/cpu.sh
```

### Check tmux CPU Usage

```bash
# Watch tmux resource usage
top -p $(pgrep tmux)
```

## Recommended Configurations

### Low-Power / SSH Sessions

```bash
set -g @powerkit_status_interval '15'
set -g @powerkit_plugins 'datetime,hostname'
```

### Standard Desktop

```bash
set -g @powerkit_status_interval '5'
set -g @powerkit_plugins 'datetime,cpu,memory,git,battery'
```

### Developer Workstation

```bash
set -g @powerkit_status_interval '3'
set -g @powerkit_plugins 'datetime,git,kubernetes,cloud,cpu,memory,disk'
```

### Media / Streaming

```bash
set -g @powerkit_status_interval '2'
set -g @powerkit_plugins 'datetime,nowplaying,volume,audiodevices,microphone,camera'
set -g @powerkit_plugin_nowplaying_cache_ttl '1'
```

## Troubleshooting Performance

### Status Bar Lag

1. Reduce number of plugins
2. Increase cache TTLs
3. Increase status interval
4. Check for slow network plugins (weather, external_ip)

### High CPU Usage

1. Check if plugins are caching properly
2. Increase status interval
3. Disable expensive plugins (kubernetes connectivity check, etc.)

### Stale Data

1. Reduce cache TTL for affected plugin
2. Press `prefix + Q` to clear cache
3. Check if plugin is erroring (falls back to cache)
