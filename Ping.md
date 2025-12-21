# Ping Plugin

Display network latency to a configurable target host.

## Overview

The Ping plugin shows round-trip latency (in milliseconds) to a specified host, useful for monitoring network connectivity and response times.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `ping` | Yes | Network connectivity testing tool (usually pre-installed) |

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_ping_icon` | `` | Icon displayed for ping |
| `@powerkit_plugin_ping_host` | `8.8.8.8` | Target host to ping (Google DNS by default) |
| `@powerkit_plugin_ping_count` | `1` | Number of ping packets to send |
| `@powerkit_plugin_ping_timeout` | `2` | Timeout in seconds |
| `@powerkit_plugin_ping_unit` | `ms` | Unit suffix |
| `@powerkit_plugin_ping_cache_ttl` | `15` | Cache duration in seconds |
| `@powerkit_plugin_ping_warning_threshold` | `100` | Latency (ms) to trigger warning color |
| `@powerkit_plugin_ping_critical_threshold` | `300` | Latency (ms) to trigger critical color |

## Usage Examples

### Use Cloudflare DNS Instead

```bash
set -g @powerkit_plugin_ping_host "1.1.1.1"
```

### Monitor Custom Server

```bash
set -g @powerkit_plugin_ping_host "my-server.example.com"
set -g @powerkit_plugin_ping_warning_threshold "50"
set -g @powerkit_plugin_ping_critical_threshold "150"
```

## Notes

- Default host is Google DNS (8.8.8.8) - works out of the box
- Uses the system `ping` command
