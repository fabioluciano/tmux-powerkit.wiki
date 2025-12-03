# Performance & Caching

Optimize Tokyo Night theme for best performance with smart caching strategies.

## Overview

The theme uses an intelligent caching system to minimize CPU usage while keeping information current. Understanding cache behavior helps you balance responsiveness with performance.

## Cache System

### How Caching Works

Each plugin caches its output for a configurable time (TTL - Time To Live):

1. **First call**: Plugin executes, output is cached with timestamp
2. **Subsequent calls**: Cached value returned if TTL not expired
3. **After TTL**: Plugin executes again, cache refreshed

This dramatically reduces CPU usage, especially for expensive operations (API calls, system queries).

### Cache Storage

Cache files are stored following XDG Base Directory Specification:

**Primary location** (XDG compliant):
```
${XDG_CACHE_HOME}/tmux-tokyo-night/
# Usually: ~/.cache/tmux-tokyo-night/
```

**Fallback location** (legacy systems):
```
/tmp/tmux-tokyo-night-cache/
```

Each plugin has its own cache file:
```
~/.cache/tmux-tokyo-night/weather.cache
~/.cache/tmux-tokyo-night/cpu.cache
~/.cache/tmux-tokyo-night/git.cache
~/.cache/tmux-tokyo-night/audiodevices.cache
~/.cache/tmux-tokyo-night/packages.cache
~/.cache/tmux-tokyo-night/camera.cache
~/.cache/tmux-tokyo-night/microphone.cache
```

Cache files contain:
- Last update timestamp
- Plugin output
- Persist across system reboots (XDG cache)
- Automatically managed with keybinding system

## Default Cache TTL by Plugin

| Plugin | Default TTL | Rationale |
|--------|-------------|-----------|
| **CPU** | 2s | Frequent updates for monitoring |
| **Memory** | 2s | Frequent updates for monitoring |
| **Network** | 2s | Real-time bandwidth tracking |
| **LoadAvg** | 2s | System load monitoring |
| **Git** | 2s | Branch changes during development |
| **Disk** | 10s | Changes slowly |
| **Battery** | 10s | Changes slowly |
| **WiFi** | 5s | Balance between updates and performance |
| **VPN** | 5s | Connection state monitoring |
| **Bluetooth** | 5s | State doesn't change often |
| **Kubernetes** | 5s | Context/namespace switches |
| **Temperature** | 5s | Changes moderately |
| **Uptime** | 60s | Changes very slowly |
| **External IP** | 300s (5m) | Rarely changes, API call |
| **Weather** | 900s (15m) | Weather changes slowly, API call |
| **Packages** | 1800s (30m) | Updates check is expensive |
| **Volume** | 2s | User interaction tracking |
| **AudioDevices** | 5s | Device changes |
| **Now Playing** | 5s | Track changes |
| **Cloud** | 10s | Context switches |
| **Brightness** | 5s | Changes moderately |
| **Camera** | 1s | Privacy-focused real-time monitoring |
| **Microphone** | 2s | Audio activity detection |
| **Hostname** | N/A | Static, no cache needed |
| **Datetime** | N/A | Built-in tmux function |

## Optimization Strategies

### For Different Use Cases

#### High Performance (Minimal CPU)

Increase cache TTL across the board:

```bash
set -g @theme_plugin_cpu_cache_ttl 5
set -g @theme_plugin_memory_cache_ttl 5
set -g @theme_plugin_network_cache_ttl 5
set -g @theme_plugin_git_cache_ttl 10
set -g @theme_plugin_kubernetes_cache_ttl 10
```

**Use when:**
- Running on low-power devices
- Battery life is critical
- You don't need real-time updates

#### Real-Time Monitoring

Decrease cache TTL for responsive updates:

```bash
set -g @theme_plugin_cpu_cache_ttl 1
set -g @theme_plugin_memory_cache_ttl 1
set -g @theme_plugin_network_cache_ttl 1
set -g @theme_plugin_kubernetes_cache_ttl 2
set -g @theme_plugin_cloud_cache_ttl 2
```

**Use when:**
- Monitoring system performance
- Actively developing with K8s/Cloud
- You need immediate feedback

#### Balanced (Default)

Use default values - already optimized for most use cases.

### Selective Optimization

Optimize only plugins you use actively:

```bash
# Keep Git responsive during development
set -g @theme_plugin_git_cache_ttl 1

# Audio devices change infrequently
set -g @theme_plugin_audiodevices_cache_ttl 10

# Package updates check is expensive
set -g @theme_plugin_packages_cache_ttl 1800  # 30 minutes

# Weather doesn't need frequent updates
set -g @theme_plugin_weather_cache_ttl 1800  # 30 minutes

# Battery updates can be slower
set -g @theme_plugin_battery_cache_ttl 30

# Default values for everything else
```

## tmux Refresh Rate

### Status Interval

The theme respects tmux's global status interval:

```bash
# Default: 2 seconds
set -g status-interval 2

# Faster refresh (higher CPU)
set -g status-interval 1

# Slower refresh (lower CPU)
set -g status-interval 5
```

**Important**: Plugin cache TTL is independent of `status-interval`. Even with `status-interval 1`, a plugin with `cache_ttl 10` only updates every 10 seconds.

### Relationship

```
status-interval = How often tmux refreshes the status bar
cache_ttl = How often plugin executes its command

Effective update rate = MAX(status-interval, cache_ttl)
```

**Example:**
```bash
set -g status-interval 2
set -g @theme_plugin_cpu_cache_ttl 10
```
Result: CPU plugin updates every 10 seconds (limited by cache TTL)

## Performance Metrics

### CPU Impact

Typical CPU usage with various plugin configurations (on modern hardware):

| Configuration | Plugins | CPU Usage |
|---------------|---------|-----------|
| Minimal | datetime, battery | <0.1% |
| Light | datetime, battery, cpu, memory | ~0.2% |
| Standard | datetime, battery, cpu, memory, git, kubernetes | ~0.5% |
| Heavy | All plugins enabled | ~1-2% |
| Unoptimized | All plugins, cache_ttl=1 | ~3-5% |

**Note**: Impact varies based on system, plugin combination, and cache settings.

### Memory Impact

- **Base theme**: ~1-2 MB
- **With all plugins**: ~5-10 MB
- **Cache files**: ~100 KB total

Memory impact is negligible on modern systems.

## Monitoring Performance

### Check tmux CPU Usage

```bash
# Check tmux process CPU
ps aux | grep tmux

# More detailed
top -p $(pgrep tmux)
```

### Check Plugin Execution Time

Test individual plugin performance:

```bash
# Time a plugin execution
time ~/.config/tmux/plugins/tmux-tokyo-night/src/plugin/cpu.sh
time ~/.config/tmux/plugins/tmux-tokyo-night/src/plugin/git.sh
```

### Identify Slow Plugins

If tmux feels slow:

1. **Disable plugins one by one** to identify culprit
2. **Increase cache TTL** for slow plugins  
3. **Check external dependencies** (e.g., slow network for weather/external_ip)
4. **Monitor expensive operations** (packages updates, API calls)

## Cache Management

### Interactive Cache Clearing

**New Feature**: Use the built-in keybinding for instant cache clearing:

```bash
# Press prefix + Q (default)
prefix + Q
```

**Features:**
- Clears all plugin caches instantly
- Immediate status bar refresh
- XDG-compliant cache management
- Configurable keybinding

**Configuration:**
```bash
# Change cache clear keybinding (default: Q)
set -g @theme_plugin_cache_clear_key 'R'   # Use prefix + R instead
set -g @theme_plugin_cache_clear_key 'C'   # Use prefix + C instead
```

### Manual Cache Clearing

#### Clear All Caches

```bash
# Remove all cache files
rm -rf ${XDG_CACHE_HOME:-$HOME/.cache}/tmux-tokyo-night/
# Fallback for systems without XDG
rm -rf /tmp/tmux-tokyo-night-cache/
```

Caches will rebuild automatically.

#### Clear Specific Plugin Cache

```bash
# Clear CPU cache
rm ${XDG_CACHE_HOME:-$HOME/.cache}/tmux-tokyo-night/cpu.cache

# Clear weather cache  
rm ${XDG_CACHE_HOME:-$HOME/.cache}/tmux-tokyo-night/weather.cache
```

### Disable Caching (Not Recommended)

Set cache TTL to 0 to disable caching:

```bash
set -g @theme_plugin_cpu_cache_ttl 0
```

**Warning**: This significantly increases CPU usage. Only do this for debugging.

## Best Practices

### 1. Start Conservative

Begin with default cache values, increase if needed:

```bash
# Start with defaults
set -g @theme_plugins 'datetime,battery,cpu,memory'

# If CPU usage is high, increase TTL
set -g @theme_plugin_cpu_cache_ttl 5
set -g @theme_plugin_memory_cache_ttl 5
```

### 2. Match TTL to Update Needs

| Data Type | Typical TTL |
|-----------|-------------|
| Real-time metrics | 1-2s |
| Moderate updates | 5-10s |
| Slow-changing data | 30-60s |
| API calls | 300-900s |
| Very expensive operations | 1800-3600s |

### 3. Consider Battery Life

On laptops, longer cache TTL extends battery life:

```bash
# Battery-optimized configuration
set -g @theme_plugin_cpu_cache_ttl 10
set -g @theme_plugin_memory_cache_ttl 10
set -g @theme_plugin_network_cache_ttl 10
set -g @theme_plugin_weather_cache_ttl 1800
```

### 4. Profile Your Workflow

- **Actively developing?** Lower Git/Kubernetes/Cloud cache TTL
- **Monitoring systems?** Lower CPU/Memory/Network cache TTL
- **Audio production?** Lower AudioDevices/Volume cache TTL
- **Casual use?** Use defaults or increase TTL

### 5. Respect External APIs

For plugins using external services (Weather, External IP):

```bash
# Be kind to free APIs
set -g @theme_plugin_weather_cache_ttl 900      # 15 min minimum
set -g @theme_plugin_external_ip_cache_ttl 300  # 5 min minimum
```

Excessive requests may result in rate limiting.

## Troubleshooting

### High CPU Usage

1. **Identify expensive plugins**:
   ```bash
   # Test each plugin
time ~/.config/tmux/plugins/tmux-tokyo-night/src/plugin/weather.sh
time ~/.config/tmux/plugins/tmux-tokyo-night/src/plugin/packages.sh
   ```

2. **Increase cache TTL** for slow plugins
3. **Disable unused plugins**
4. **Check external dependencies** (slow network, unresponsive APIs)

### Stale Data

If data seems outdated:

1. **Check cache TTL**: May be too high
2. **Verify plugin works**: Test directly
3. **Clear cache**: `rm -rf /tmp/tmux-tokyo-night-cache/`
4. **Reload tmux**: `tmux source ~/.tmux.conf`

### Cache Not Working

1. **Check /tmp directory**: Ensure writable
2. **Verify cache files created**:
   ```bash
   ls -la /tmp/tmux-tokyo-night-cache/
   ```
3. **Check timestamps**:
   ```bash
   stat /tmp/tmux-tokyo-night-cache/cpu.cache
   ```

## Advanced Configuration

### Conditional Cache TTL

Different TTL based on environment:

```bash
# In ~/.tmux.conf
if-shell "[ $HOSTNAME = 'laptop' ]" \
  "set -g @theme_plugin_cpu_cache_ttl 10" \
  "set -g @theme_plugin_cpu_cache_ttl 2"
```

### Plugin-Specific Tuning

Example optimized configuration:

```bash
# Real-time monitoring (1-2s)
set -g @theme_plugin_cpu_cache_ttl 2
set -g @theme_plugin_memory_cache_ttl 2
set -g @theme_plugin_network_cache_ttl 2

# Moderate updates (5-10s)
set -g @theme_plugin_git_cache_ttl 5
set -g @theme_plugin_kubernetes_cache_ttl 5
set -g @theme_plugin_cloud_cache_ttl 5
set -g @theme_plugin_audiodevices_cache_ttl 5
set -g @theme_plugin_nowplaying_cache_ttl 5
set -g @theme_plugin_battery_cache_ttl 10
set -g @theme_plugin_disk_cache_ttl 10

# Infrequent updates (60s+)
set -g @theme_plugin_uptime_cache_ttl 60

# External APIs (300-900s)
set -g @theme_plugin_external_ip_cache_ttl 300
set -g @theme_plugin_weather_cache_ttl 900

# Very expensive (3600s)
set -g @theme_plugin_packages_cache_ttl 1800
```

## Related

- [Plugin System Overview](Plugin-System-Overview) - All available plugins
- [Global Configuration](Global-Configuration) - Theme settings
- [Quick Start](Quick-Start) - Getting started
