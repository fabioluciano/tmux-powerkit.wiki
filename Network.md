# Network Plugin

Monitor network traffic with intelligent threshold-based visibility and bandwidth usage display.

## Overview

The network plugin displays real-time network traffic (upload/download) with intelligent threshold-based visibility. It only appears when significant network activity is detected, keeping your status bar clean during periods of low activity.

**🔄 Conditional Plugin**: This plugin automatically appears only when network traffic exceeds the configured threshold, providing relevant information when you need it most.

## Features

- 📊 Real-time upload/download traffic display
- 🎯 Intelligent threshold-based visibility  
- 🚀 Automatic unit scaling (KB/s, MB/s, GB/s)
- 🔍 Automatic network interface detection
- ⚡ Cached for performance
- 🎨 Customizable format and colors

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_network_icon` | `󰛳` | Network icon |
| `@powerkit_plugin_network_accent_color` | `secondary` | Network traffic color |
| `@powerkit_plugin_network_accent_color_icon` | `active` | Network traffic icon color |
| `@powerkit_plugin_network_interface` | ` ` | Network interface (auto-detect if empty) |
| `@powerkit_plugin_network_cache_ttl` | `4` | Cache time in seconds |
| `@powerkit_plugin_network_threshold` | `0` | Traffic threshold in bytes/s |

## Threshold System

The plugin uses a configurable threshold system to determine when to display network information:

- **Default Threshold**: 50 KB/s (51,200 bytes/s)
- **Purpose**: Prevents display during minimal background activity
- **Behavior**: Plugin appears only when total traffic (upload + download) exceeds threshold

### Threshold Examples

```bash
# Show on any network activity (1 KB/s)
set -g @powerkit_plugin_network_threshold '1024'

# Show only on significant activity (100 KB/s)  
set -g @powerkit_plugin_network_threshold '102400'

# Show on heavy usage (1 MB/s)
set -g @powerkit_plugin_network_threshold '1048576'

# Always show (0 threshold)
set -g @powerkit_plugin_network_threshold '0'
```

## Configuration Examples

### Basic Setup

```bash
# Enable network plugin with default threshold
set -g @powerkit_plugins 'network'
```

### Custom Threshold

```bash
# Show network info when traffic > 100 KB/s
set -g @powerkit_plugins 'network'
set -g @powerkit_plugin_network_threshold '102400'
```

### Custom Format and Icons

```bash
# Custom network display
set -g @powerkit_plugin_network_icon_upload '⬆'
set -g @powerkit_plugin_network_icon_download '⬇'
set -g @powerkit_plugin_network_format '{up_icon} {up} | {down_icon} {down}'

# Custom colors
set -g @powerkit_plugin_network_accent_color 'success'
set -g @powerkit_plugin_network_accent_color_icon 'success'
```

### Performance Tuning

```bash
# Update every 2 seconds for more responsive display
set -g @powerkit_plugin_network_cache_ttl '2'

# Update every 5 seconds to reduce overhead
set -g @powerkit_plugin_network_cache_ttl '5'
```

## Platform Support

| Platform | Support | Interface Detection |
|----------|---------|-------------------|
| **Linux** | ✅ Full | `/proc/net/dev` |
| **macOS** | ✅ Full | `netstat -ibn` |
| **BSD** | ✅ Full | `netstat -ibn` |

## Interface Detection

The plugin automatically detects and monitors the primary network interface:

1. **Linux**: Parses `/proc/net/dev` for active interfaces
2. **macOS/BSD**: Uses `netstat -ibn` for interface statistics
3. **Filtering**: Excludes loopback and virtual interfaces
4. **Priority**: Prefers interfaces with active traffic

## Traffic Calculation

- **Measurement**: Bytes per second over the cache interval
- **Calculation**: (current_bytes - previous_bytes) / cache_ttl
- **Units**: Automatically scales (B/s, KB/s, MB/s, GB/s)
- **Precision**: 1 decimal place for values ≥ 10, 2 decimals for < 10

## Use Cases

### Development Environment

```bash
# Monitor API calls and file transfers
set -g @powerkit_plugins 'git,network,cpu'
set -g @powerkit_plugin_network_threshold '10240'  # 10 KB/s
```

### Server Monitoring

```bash
# Track server traffic with low threshold
set -g @powerkit_plugins 'datetime,hostname,network,cpu,memory'
set -g @powerkit_plugin_network_threshold '1024'   # 1 KB/s
```

### Bandwidth Monitoring

```bash
# Only show during significant transfers
set -g @powerkit_plugins 'network,disk,temperature'
set -g @powerkit_plugin_network_threshold '1048576' # 1 MB/s
```

## Troubleshooting

### Network Not Showing

1. **Check threshold setting**:
   ```bash
   tmux show-option -g @powerkit_plugin_network_threshold
   ```

2. **Monitor actual traffic**:
   ```bash
   # Linux
   cat /proc/net/dev
   
   # macOS/BSD
   netstat -ibn
   ```

3. **Test with zero threshold**:
   ```bash
   set -g @powerkit_plugin_network_threshold '0'
   ```

### High CPU Usage

If the network plugin is causing high CPU usage:

1. **Increase cache TTL**:
   ```bash
   set -g @powerkit_plugin_network_cache_ttl '5'
   ```

2. **Raise threshold**:
   ```bash
   set -g @powerkit_plugin_network_threshold '102400'  # 100 KB/s
   ```

### Inaccurate Readings

1. **Check interface detection**: Plugin automatically selects primary interface
2. **Verify permissions**: Ensure read access to `/proc/net/dev` (Linux)
3. **Wait for stabilization**: First few readings may be inaccurate

## Integration Examples

### System Monitoring Dashboard

```bash
set -g @powerkit_plugins 'cpu,memory,disk,network,temperature'
set -g @powerkit_plugin_network_threshold '51200'
```

### Minimal Network Monitor

```bash
set -g @powerkit_plugins 'datetime,network,hostname'
set -g @powerkit_plugin_network_threshold '10240'
```

### Development Workflow

```bash
set -g @powerkit_plugins 'git,network,battery'
set -g @powerkit_plugin_network_threshold '25600'  # 25 KB/s
```

## Related Plugins

- [WiFi Plugin](WiFi) - WiFi connection status
- [VPN Plugin](VPN) - VPN connection monitoring
- [External IP Plugin](External_IP) - Public IP address

## Technical Details

- **Data Source**: `/proc/net/dev` (Linux), `netstat -ibn` (macOS/BSD)
- **Update Frequency**: Every 3 seconds (configurable)
- **Calculation Method**: Delta over time interval
- **Interface Priority**: Based on traffic volume and interface type