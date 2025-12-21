# External IP Plugin

Display your public IP address in the status bar.

## Overview

The External IP plugin fetches and displays your public IP address. Useful for verifying VPN connections, monitoring IP changes, and network troubleshooting.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `curl` | Yes | HTTP client for API requests |

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_external_ip_icon` | `󰩟` | Default icon |
| `@powerkit_plugin_external_ip_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_external_ip_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_external_ip_cache_ttl` | `300` | Cache time in seconds (5 min) |

## Configuration Examples

### Basic Setup

```bash
set -g @powerkit_plugins 'external_ip'
```

### Custom Icon and Colors

```bash
# Alternative icons
set -g @powerkit_plugin_external_ip_icon '🌐'
set -g @powerkit_plugin_external_ip_accent_color 'primary'
```

### Update Frequency

```bash
# More frequent updates (2 minutes)
set -g @powerkit_plugin_external_ip_cache_ttl 120

# Less frequent (10 minutes - reduces API calls)
set -g @powerkit_plugin_external_ip_cache_ttl 600
```

## Output Format

Displays your public IPv4 address:

```
🌐 203.0.113.42      # Public IP address
🌐 198.51.100.1      # Another example
```

## Conditional Display

The External IP plugin is **conditional** - it only appears when:
- ✅ Internet connection is active
- ✅ API request succeeds

The plugin is hidden when:
- ❌ No internet connection
- ❌ API request fails
- ❌ Timeout occurs

This ensures a clean status bar when offline.

## Platform Support

| Platform | Status | Requirements |
|----------|--------|--------------|
| macOS | ✅ Full | `curl` installed |
| Linux | ✅ Full | `curl` installed |
| BSD | ✅ Full | `curl` installed |
| Windows (WSL) | ✅ Full | `curl` installed in WSL |

**Internet Required**: This plugin needs an active internet connection.

## API Details

- **Service**: [api.ipify.org](https://www.ipify.org/)
- **Method**: `curl -s https://api.ipify.org`
- **Rate Limits**: Unlimited for reasonable use
- **Privacy**: No API key required, minimal logging
- **Response**: Plain text IPv4 address

### Alternative API Services

You can modify the plugin to use alternative services:
- `https://ifconfig.me`
- `https://icanhazip.com`
- `https://checkip.amazonaws.com`

## Complete Example

```bash
# Enable external IP monitoring
set -g @powerkit_plugins 'datetime,wifi,vpn,external_ip'

# Custom IP icon
set -g @powerkit_plugin_external_ip_icon ' '

# Blue accent color
set -g @powerkit_plugin_external_ip_accent_color 'primary'

# Update every 10 minutes
set -g @powerkit_plugin_external_ip_cache_ttl 600
```

## Use Cases

### VPN Verification
Confirm VPN is working by checking IP change:
```bash
set -g @powerkit_plugins 'vpn,external_ip,wifi'
```

**Before VPN**: `🌐 203.0.113.42` (your ISP's IP)  
**After VPN**: `🌐 198.51.100.1` (VPN provider's IP)

### Network Troubleshooting
Monitor IP changes and connectivity:
```bash
set -g @powerkit_plugins 'external_ip,network,wifi'
```

### Remote Work
Verify you're on expected network:
```bash
set -g @powerkit_plugin_external_ip_cache_ttl 300  # Check every 5 min
```

### Dynamic IP Monitoring
Track when your ISP changes your IP:
```bash
set -g @powerkit_plugin_external_ip_cache_ttl 60  # Frequent checks
```

## Troubleshooting

### IP not showing

1. **Check internet connection**:
   ```bash
   ping -c 1 8.8.8.8
   ```

2. **Test API directly**:
   ```bash
   curl -s https://api.ipify.org
   ```

3. **Verify curl installed**:
   ```bash
   which curl
   ```

4. **Test plugin**:
   ```bash
   ~/.tmux/plugins/tmux-powerkit/src/plugin/external_ip.sh
   ```

### Shows old IP

- **Cache TTL**: IP is cached; wait for TTL to expire
- **Manual refresh**: `tmux source ~/.tmux.conf` to reload
- **Reduce TTL**: Lower `cache_ttl` for faster updates

### Shows local IP instead of public

- The plugin should only show public IPs from the API
- If seeing `192.168.x.x` or `10.x.x.x`, the plugin may be misconfigured
- Verify the plugin script is using the correct API

### Slow to appear

- **API latency**: Initial request may take 1-2 seconds
- **Network speed**: Depends on internet connection
- **Timeout**: Plugin has timeout to avoid hanging

## Performance

- **Update frequency**: Configurable via `cache_ttl` (default: 5 minutes)
- **Cache**: Heavily cached to minimize API calls
- **Network impact**: Minimal (one small HTTP request per cache interval)
- **API limits**: ipify.org has no strict rate limits for reasonable use

## Privacy Considerations

### What's Shared
- **Your IP**: Visible to api.ipify.org (necessary to return it)
- **Timestamp**: When you made the request
- **User Agent**: curl's default user agent

### Privacy Tips
1. **Cache wisely**: Longer cache TTL = fewer API requests = less tracking
2. **VPN awareness**: Your IP is visible to the API service
3. **Alternative APIs**: Switch to privacy-focused IP services if desired
4. **Screen sharing**: Be aware your IP is visible when sharing screen

### Security
- **No authentication**: No API key means no account tracking
- **HTTPS**: Connection is encrypted
- **Minimal data**: Only returns IP, no other information collected

## Tips

1. **Verify VPN**: Check IP before/after connecting to VPN
2. **Reasonable cache**: 5-10 minutes is ideal for most use cases
3. **API courtesy**: Don't set `cache_ttl` below 1 minute
4. **Dynamic IP**: Useful for ISPs that change IPs frequently
5. **Combine with VPN plugin**: See both VPN status and IP together
6. **Network changes**: IP updates when switching networks (after cache expires)

## IPv6 Support

Currently, the plugin shows IPv4 addresses only. For IPv6:

```bash
# Modify the plugin to use IPv6 API
curl -s https://api64.ipify.org  # Returns IPv6 if available
```

## Related

- [VPN Plugin](VPN) - Monitor VPN connections
- [WiFi Plugin](WiFi) - Monitor WiFi status
- [Network Plugin](Network) - Monitor bandwidth usage
- [Performance & Caching](Performance-Caching) - Optimize cache settings
