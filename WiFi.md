# WiFi Plugin

Monitor WiFi connection status and signal strength in your status bar.

## Overview

The WiFi plugin displays your current WiFi network name (SSID) and signal strength. Useful for monitoring connectivity, especially on laptops.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `nmcli` (Linux) | Yes (Linux) | NetworkManager command-line tool |
| `airport` (macOS) | Yes (macOS) | WiFi command-line tool (built-in on macOS) |

Note: On Linux, alternatively uses `iwgetid` if NetworkManager is not available.

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_wifi_icon` | `󰤨` | Default icon (full signal) |
| `@powerkit_plugin_wifi_icon_disconnected` | `󰤭` | Icon when disconnected |
| `@powerkit_plugin_wifi_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_wifi_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_wifi_disconnected_accent_color` | `error` | Accent color when disconnected |
| `@powerkit_plugin_wifi_disconnected_accent_color_icon` | `error-strong` | Icon color when disconnected |
| `@powerkit_plugin_wifi_show_ssid` | `true` | Show network name (SSID) |
| `@powerkit_plugin_wifi_show_ip` | `false` | Show IP address instead of SSID |
| `@powerkit_plugin_wifi_show_signal` | `false` | Show signal strength percentage |
| `@powerkit_plugin_wifi_hide_when_connected` | `false` | Hide plugin when connected (alert mode) |
| `@powerkit_plugin_wifi_cache_ttl` | `15` | Cache time in seconds |

**Note:** Signal strength automatically changes icon: `󰤯` (0-20%), `󰤟` (21-40%), `󰤢` (41-60%), `󰤥` (61-80%), `󰤨` (81-100%)

## Configuration Examples

### Basic Setup

```bash
set -g @powerkit_plugins 'wifi'
```

### Show Signal Strength

```bash
# Show signal percentage
set -g @powerkit_plugin_wifi_show_signal 'true'
```

### Show IP Address

```bash
# Show IP instead of SSID
set -g @powerkit_plugin_wifi_show_ip 'true'
set -g @powerkit_plugin_wifi_show_ssid 'false'
```

### Custom Icons and Colors

```bash
# Custom icons
set -g @powerkit_plugin_wifi_icon '󰖩'
set -g @powerkit_plugin_wifi_icon_disconnected '󰖪'
set -g @powerkit_plugin_wifi_accent_color 'success'
```

### Update Frequency

```bash
# More frequent updates
set -g @powerkit_plugin_wifi_cache_ttl 5
```

### Alert Mode (Show Only When Disconnected)

```bash
# Hide WiFi when connected, show only as disconnection alert
set -g @powerkit_plugin_wifi_hide_when_connected 'true'
```

This is useful if you only want to see the WiFi indicator when there's a problem.

## Output Format

Displays SSID and signal strength:

```
直 MyNetwork 100%    # Connected, excellent signal
直 Office-5G 75%     # Connected, good signal
直 Cafe-WiFi 25%     # Connected, weak signal
```

**Signal Strength Levels:**
- 75-100%: Excellent (green)
- 50-74%: Good (yellow)
- 25-49%: Fair (orange)
- 0-24%: Poor (red)

## Conditional Display

The WiFi plugin is **conditional** - it only appears when:
- ✅ WiFi is connected to a network
- ✅ WiFi adapter is enabled

The plugin is hidden when:
- ❌ WiFi is disconnected
- ❌ WiFi adapter is disabled
- ❌ Using wired Ethernet only
- ❌ No WiFi hardware detected

## Platform Support

| Platform | Detection Method | Status |
|----------|-----------------|--------|
| macOS | `networksetup -getairportnetwork` | ✅ Full |
| Linux | `nmcli` or `iwgetid` | ✅ Full |
| BSD | `ifconfig` | ⚠️ Limited |

### Linux Requirements

The plugin works with either NetworkManager or wireless-tools:

```bash
# Ubuntu/Debian (NetworkManager)
sudo apt install network-manager

# Ubuntu/Debian (wireless-tools alternative)
sudo apt install wireless-tools

# Fedora/RHEL
sudo dnf install NetworkManager

# Arch
sudo pacman -S networkmanager
```

## Complete Example

```bash
# Enable WiFi monitoring
set -g @powerkit_plugins 'datetime,wifi,vpn,external_ip'

# Custom WiFi icon
set -g @powerkit_plugin_wifi_icon '󰖩 '

# Green accent color
set -g @powerkit_plugin_wifi_accent_color 'success'

# Update every 3 seconds
set -g @powerkit_plugin_wifi_cache_ttl 3
```

## Signal Strength

### Interpretation

| Percentage | Description | Quality |
|------------|-------------|---------|
| 90-100% | Excellent | Best performance |
| 75-89% | Very Good | Great for streaming |
| 60-74% | Good | Reliable for most tasks |
| 40-59% | Fair | Usable but may lag |
| 20-39% | Poor | Slow, unstable |
| 0-19% | Very Poor | Nearly unusable |

### Icons by Signal

Some themes may show different icons based on signal strength:
- 📶 Full signal (75-100%)
- 📵 Weak signal (0-25%)

## Troubleshooting

### WiFi not showing (but connected)

1. **Verify WiFi connection**:
   ```bash
   # macOS
   networksetup -getairportnetwork en0
   
   # Linux (NetworkManager)
   nmcli device wifi list
   
   # Linux (wireless-tools)
   iwgetid
   ```

2. **Test plugin directly**:
   ```bash
   ~/.tmux/plugins/tmux-powerkit/src/plugin/wifi.sh
   ```

3. **Check WiFi interface name**:
   - macOS: Usually `en0`
   - Linux: Usually `wlan0`, `wlp2s0`, etc.

### Wrong SSID displayed

- **Stale cache**: Wait for cache TTL or reload tmux
- **Multiple adapters**: Plugin shows the first active WiFi adapter
- **Manual**: Check with `networksetup -listallhardwareports` (macOS)

### Signal strength not accurate

- **Platform limitations**: Signal strength calculation varies by platform
- **Drivers**: Some WiFi drivers report less accurate signal data
- **Interference**: WiFi signal can fluctuate rapidly

### Plugin shows when using Ethernet

The WiFi plugin should hide when using wired connections. If it doesn't:
- Ensure conditional plugin support is enabled
- Verify WiFi is actually disabled
- Check that you're not connected to both WiFi and Ethernet

## Performance

- **Update frequency**: Configurable via `cache_ttl` (default: 5s)
- **Cache**: Cached to avoid constant system queries
- **CPU impact**: Very low (simple system command)
- **Network impact**: None (reads local WiFi state)

## Use Cases

### Mobile Work
Monitor connectivity while moving between locations:
```bash
set -g @powerkit_plugins 'wifi,battery,datetime'
```

### Network Diagnostics
Combine with network metrics:
```bash
set -g @powerkit_plugins 'wifi,network,vpn,external_ip'
```

### Roaming
Track WiFi status when switching networks:
```bash
set -g @powerkit_plugin_wifi_cache_ttl 2  # Fast updates
```

## Tips

1. **Signal awareness**: Low signal warns you before connection issues
2. **Network names**: SSID helps identify which network you're on
3. **Auto-hide**: Plugin disappears when disconnected (clean status bar)
4. **Combine with VPN**: See both WiFi and VPN status together
5. **Battery life**: WiFi plugin helps identify power-hungry networks

## Security Considerations

- **SSID visibility**: Your network name is visible in tmux
- **Public WiFi**: Plugin makes it obvious when connected to public networks
- **Privacy**: Consider this if sharing your screen

## Related

- [VPN Plugin](VPN) - Monitor VPN connections
- [External IP Plugin](External_IP) - Display public IP address
- [Network Plugin](Network) - Monitor bandwidth usage
- [Bluetooth Plugin](Bluetooth) - Monitor Bluetooth status
