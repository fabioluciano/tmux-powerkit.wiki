# VPN Plugin

Monitor VPN connection status in your status bar.

## Overview

The VPN plugin displays your current VPN connection status and VPN name. Essential for security-conscious users and remote workers who need to ensure VPN connectivity.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `warp-cli` | One of | Cloudflare WARP CLI |
| `tailscale` | One of | Tailscale VPN client |
| `wg` | One of | WireGuard tools |
| `openvpn` | One of | OpenVPN client |
| `nmcli` | One of (Linux) | NetworkManager CLI |
| `scutil` | One of (macOS) | macOS System Configuration utility |

**Note:** At least one VPN detection tool must be installed. The plugin will check available tools and use the first one that detects an active VPN connection.

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_vpn_icon` | `` | Icon when connected |
| `@powerkit_plugin_vpn_icon_disconnected` | `󰫞` | Icon when disconnected |
| `@powerkit_plugin_vpn_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_vpn_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_vpn_show_name` | `true` | Show VPN/server name |
| `@powerkit_plugin_vpn_show_ip` | `false` | Show VPN IP address |
| `@powerkit_plugin_vpn_show_when_disconnected` | `false` | Show when not connected |
| `@powerkit_plugin_vpn_max_length` | `20` | Max name length |
| `@powerkit_plugin_vpn_cache_ttl` | `15` | Cache time in seconds |

**Supported VPN providers:** WireGuard, OpenVPN, Tailscale, Cloudflare WARP, FortiClient, macOS System VPN, NetworkManager VPN

## Configuration Examples

### Basic Setup

```bash
set -g @powerkit_plugins 'vpn'
```

### Show When Disconnected

```bash
# Always show VPN status (even when disconnected)
set -g @powerkit_plugin_vpn_show_when_disconnected 'true'
```

### Show VPN Name

```bash
# Show VPN connection name
set -g @powerkit_plugin_vpn_show_name 'true'
set -g @powerkit_plugin_vpn_max_length '25'
```

### Custom Icons and Colors

```bash
# Custom icons for different states
set -g @powerkit_plugin_vpn_icon '🔒'
set -g @powerkit_plugin_vpn_icon_disconnected '🔓'

# Different colors for different states
set -g @powerkit_plugin_vpn_connected_accent_color 'success'
set -g @powerkit_plugin_vpn_disconnected_accent_color 'error'
```

## Output Format

Displays VPN connection name:

```
嬨 Corporate-VPN     # Connected to Corporate-VPN
嬨 Mullvad-NYC      # Connected to Mullvad NYC server
嬨 NordVPN-US       # Connected to NordVPN US
```

## Conditional Display

The VPN plugin is **conditional** - it only appears when:
- ✅ VPN connection is active
- ✅ VPN process is running

The plugin is hidden when:
- ❌ VPN is disconnected
- ❌ No VPN software running
- ❌ VPN interface is down

This ensures your status bar stays clean when VPN is not in use.

## Platform Support

| Platform | Detection Method | Status |
|----------|-----------------|--------|
| macOS | `scutil --nc list` | ✅ Full |
| Linux | `pgrep` + interface check | ✅ Full |
| BSD | `ifconfig` | ⚠️ Limited |

### Supported VPN Types

The plugin detects various VPN implementations:

**macOS:**
- Built-in VPN (L2TP, PPTP, Cisco IPSec)
- Third-party VPN apps

**Linux:**
- OpenVPN
- WireGuard
- NetworkManager VPN
- vpnc
- strongSwan
- Any VPN creating `tun*` or `wg*` interfaces

## Detection Logic

### macOS
Uses `scutil --nc list` to check active VPN connections.

### Linux
Checks for:
1. VPN processes: `openvpn`, `wireguard`, `vpnc`, etc.
2. VPN interfaces: `tun*`, `wg*`, `ppp*`

Returns the VPN connection name when active.

## Complete Example

```bash
# Enable VPN monitoring
set -g @powerkit_plugins 'datetime,wifi,vpn,external_ip'

# Custom VPN icon
set -g @powerkit_plugin_vpn_icon '🔒 '

# Green accent when connected
set -g @powerkit_plugin_vpn_accent_color 'success'

# Check VPN status every 3 seconds
set -g @powerkit_plugin_vpn_cache_ttl 3
```

## Use Cases

### Remote Work
Ensure VPN is connected before accessing corporate resources:
```bash
set -g @powerkit_plugins 'vpn,wifi,external_ip'
```

### Privacy-Conscious
Monitor VPN status for privacy protection:
```bash
set -g @powerkit_plugins 'vpn,wifi,network'
```

### Security Compliance
Verify VPN connectivity for security policies:
```bash
set -g @powerkit_plugin_vpn_cache_ttl 2  # Frequent checks
```

## Troubleshooting

### VPN not detected (but connected)

1. **Verify VPN is running**:
   ```bash
   # macOS
   scutil --nc list
   
   # Linux (check processes)
   pgrep -a openvpn
   pgrep -a wireguard
   
   # Linux (check interfaces)
   ip link show | grep tun
   ```

2. **Test plugin directly**:
   ```bash
   ~/.tmux/plugins/tmux-powerkit/src/plugin/vpn.sh
   ```

3. **Check VPN type**: Some proprietary VPN clients may not be detected

### Wrong VPN name

- **Multiple VPNs**: Plugin shows the first active VPN it finds
- **Name format**: Depends on VPN software naming convention
- **Interfaces**: On Linux, may show interface name (e.g., `tun0`) if connection name unavailable

### VPN shows when disconnected

- **Stale cache**: Wait for cache TTL to expire
- **Zombie process**: VPN process may still be running; check with `ps aux | grep vpn`
- **Manual kill**: Stop VPN service completely

### Plugin always hidden

Ensure:
- VPN software is actually running
- VPN creates a detectable interface (tun*, wg*, ppp*)
- Plugin has permission to check processes

## Performance

- **Update frequency**: Configurable via `cache_ttl` (default: 5s)
- **Cache**: Cached to avoid constant process checks
- **CPU impact**: Very low (simple process/interface check)
- **Network impact**: None (reads local VPN state)

## Security Considerations

### Privacy
- **VPN name visibility**: VPN connection name is visible in tmux
- **Screen sharing**: Be aware if sharing your screen
- **Sensitive names**: Consider if VPN name reveals location/organization

### Monitoring
- **Connection status**: Quickly identify if VPN drops
- **Security reminder**: Visual indicator ensures you're protected
- **Compliance**: Helps maintain required VPN usage

## Tips

1. **Visual reminder**: Green accent color clearly shows VPN is active
2. **Auto-hide**: Plugin disappears when disconnected, keeping status bar clean
3. **Quick checks**: Glance at status bar instead of checking VPN app
4. **Combine with External IP**: Verify both VPN connection and IP change
5. **Failsafe**: Set low cache TTL (2-3s) for critical VPN monitoring

## Common VPN Software

### Tested & Compatible

- **OpenVPN**: ✅ Fully supported
- **WireGuard**: ✅ Fully supported
- **Cisco AnyConnect**: ✅ Works on macOS
- **GlobalProtect**: ✅ Works on macOS
- **Mullvad**: ✅ Supported
- **NordVPN**: ✅ Supported
- **ProtonVPN**: ✅ Supported
- **Built-in macOS VPN**: ✅ Fully supported

### May Require Testing

- Proprietary enterprise VPN clients
- Custom VPN implementations
- Non-standard interface names

## Related

- [WiFi Plugin](WiFi) - Monitor WiFi connection
- [External IP Plugin](External_IP) - Display public IP
- [Network Plugin](Network) - Monitor bandwidth usage
- [Bluetooth Plugin](Bluetooth) - Monitor Bluetooth status
