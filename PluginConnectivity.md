# Plugin: connectivity

Display internet connectivity status (online/offline).

## Screenshot

```
 online     # Good - green/ok
 offline    # Error - red/error
```

## Requirements

| Property | Value |
|----------|-------|
| **Platform** | All |
| **Dependencies** | `curl` (built-in on most systems) |
| **Content Type** | dynamic |
| **Presence** | always |

## Quick Start

```bash
# Enable plugin
set -g @powerkit_plugins "connectivity"
```

## Configuration Example

```bash
# Enable plugin
set -g @powerkit_plugins "connectivity"

# Host to check connectivity
set -g @powerkit_plugin_connectivity_host "https://1.1.1.1"

# Connection timeout
set -g @powerkit_plugin_connectivity_timeout "2"

# Icons
set -g @powerkit_plugin_connectivity_icon ""
set -g @powerkit_plugin_connectivity_icon_offline ""

# Cache duration (seconds)
set -g @powerkit_plugin_connectivity_cache_ttl "10"

# Show only when offline
set -g @powerkit_plugin_connectivity_show_only_on_threshold "false"
```

## Options Reference

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_plugin_connectivity_host` | string | `https://1.1.1.1` | Host URL to check connectivity |
| `@powerkit_plugin_connectivity_timeout` | number | `2` | Connection timeout in seconds |
| `@powerkit_plugin_connectivity_icon` | icon | `` | Icon when online |
| `@powerkit_plugin_connectivity_icon_offline` | icon | `` | Icon when offline |
| `@powerkit_plugin_connectivity_cache_ttl` | number | `10` | Cache duration in seconds |
| `@powerkit_plugin_connectivity_show_only_on_threshold` | bool | `false` | Only show when offline |

## States

| State | Condition | Visibility |
|-------|-----------|------------|
| `active` | Always | Visible (presence always) |

## Health Levels

| Level | Condition | Color |
|-------|-----------|-------|
| `good` | Host reachable | Green |
| `error` | Host unreachable | Red |

## Context Values

| Context | Description |
|---------|-------------|
| `online` | Internet connectivity is available |
| `offline` | Internet connectivity is not available |

## Examples

### Minimal Configuration

```bash
set -g @powerkit_plugins "connectivity"
```

### Custom Host

```bash
set -g @powerkit_plugins "connectivity"
set -g @powerkit_plugin_connectivity_host "https://google.com"
set -g @powerkit_plugin_connectivity_timeout "5"
```

### Show Only When Offline

```bash
set -g @powerkit_plugins "connectivity"
set -g @powerkit_plugin_connectivity_show_only_on_threshold "true"
```

### Paired with Ping

```bash
# Combine connectivity status with latency monitoring
set -g @powerkit_plugins "connectivity ping"
set -g @powerkit_plugin_connectivity_host "https://1.1.1.1"
set -g @powerkit_plugin_ping_host "1.1.1.1"
```

## Troubleshooting

### Always Shows Offline

1. Check if host is reachable manually:
   ```bash
   curl -I --connect-timeout 2 https://1.1.1.1
   ```

2. Verify network connection:
   ```bash
   # Check default route
   ip route  # Linux
   route -n get default  # macOS
   ```

3. Test DNS resolution (if using hostname):
   ```bash
   nslookup example.com
   dig example.com
   ```

4. Check firewall rules:
   ```bash
   # Some networks block HTTPS outbound
   # Try a different target host
   ```

### False Positives (Shows Offline When Online)

If connectivity shows offline but you have internet access:

1. Increase timeout for slow connections:
   ```bash
   set -g @powerkit_plugin_connectivity_timeout "5"
   ```

2. Try a different host:
   ```bash
   set -g @powerkit_plugin_connectivity_host "https://google.com"
   ```

3. Check if proxy is required:
   ```bash
   # Corporate environments may require proxy
   env | grep -i proxy
   ```

### Corporate Firewalls Blocking ICMP vs HTTP

Some networks block ICMP (ping) but allow HTTP/HTTPS:

- **ICMP blocked**: Use connectivity plugin (HTTP-based) instead of ping
- **HTTPS blocked**: Check if HTTP works:
  ```bash
  set -g @powerkit_plugin_connectivity_host "http://neverssl.com"
  ```
- **All outbound blocked**: Plugin will correctly show offline

**Recommendations:**
- Use `https://1.1.1.1` (Cloudflare) as default - reliable and fast
- Use `https://google.com` as alternative if Cloudflare is blocked
- Corporate environments: use internal health check endpoint

## Performance Notes

- Connectivity check adds minimal overhead (HTTP HEAD request)
- Default cache TTL is 10 seconds
- Timeout prevents hanging on unreachable hosts
- Uses curl's built-in timeout mechanism

## Use Cases

### Basic Internet Status

```bash
set -g @powerkit_plugins "connectivity"
```

### Corporate Network Monitor

```bash
set -g @powerkit_plugins "connectivity"
set -g @powerkit_plugin_connectivity_host "https://internal-health.company.com"
set -g @powerkit_plugin_connectivity_timeout "3"
```

### Minimalist Status (Hidden When Online)

```bash
set -g @powerkit_plugins "connectivity"
set -g @powerkit_plugin_connectivity_show_only_on_threshold "true"
```

## Related Plugins

- [PluginPing](PluginPing) - Network latency monitoring
- [PluginVpn](PluginVpn) - VPN connection status
- [PluginExternalip](PluginExternalip) - Public IP address
