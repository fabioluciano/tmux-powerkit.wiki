# CloudStatus Plugin

Monitor the status of cloud providers and services in your tmux status bar.

## Overview

The CloudStatus plugin monitors service status for major cloud providers and development tools through their public status APIs. It provides visual indicators when services experience outages or degraded performance.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `curl` | Yes | HTTP client for API requests |
| `jq` | No | JSON processor for parsing (optional, falls back to grep) |

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_cloudstatus_providers` | `github` | Comma-separated list of providers to monitor |
| `@powerkit_plugin_cloudstatus_separator` | ` ` | Separator between multiple providers |
| `@powerkit_plugin_cloudstatus_timeout` | `5` | API request timeout in seconds |
| `@powerkit_plugin_cloudstatus_cache_ttl` | `300` | Cache duration in seconds (5 minutes) |
| `@powerkit_plugin_cloudstatus_issues_only` | `false` | Only show providers with issues/outages |
| `@powerkit_plugin_cloudstatus_warning_accent_color` | `warning` | Color for warning status |
| `@powerkit_plugin_cloudstatus_critical_accent_color` | `error` | Color for critical status |

## Supported Providers

| Provider | Key | Icon | API Type |
|----------|-----|------|----------|
| Amazon Web Services | `aws` | 󰸏 | Custom |
| Google Cloud Platform | `gcp` | 󱇶 | Custom |
| Cloudflare | `cloudflare` | 󰸝 | StatusPage.io |
| Vercel | `vercel` | ▲ | StatusPage.io |
| Netlify | `netlify` | 󰻃 | StatusPage.io |
| DigitalOcean | `digitalocean` | 🌊 | StatusPage.io |
| GitHub | `github` | 󰊤 | StatusPage.io |
| Discord | `discord` | 󰙯 | StatusPage.io |

## Status Indicators

| Symbol | Status | Description |
|--------|--------|-------------|
| `✓` | OK | Service operational |
| `⚠` | Warning | Minor issues or degraded performance |
| `✗` | Error | Major outage or critical issues |
| `?` | Unknown | Unable to fetch status |

## Usage Examples

### Basic Setup

Monitor GitHub status:

```bash
set -g @powerkit_plugin_cloudstatus_providers "github"
```

### Multiple Providers

Monitor major cloud providers:

```bash
set -g @powerkit_plugin_cloudstatus_providers "aws,gcp,cloudflare,github"
```

### Development Stack

Monitor development and deployment services:

```bash
set -g @powerkit_plugin_cloudstatus_providers "github,vercel,netlify"
set -g @powerkit_plugin_cloudstatus_separator " | "
```

### Issues Only Mode

Only show providers with active issues:

```bash
set -g @powerkit_plugin_cloudstatus_providers "aws,gcp,github,cloudflare"
set -g @powerkit_plugin_cloudstatus_issues_only "true"
```

When all services are operational, nothing is displayed. When there's an issue:
```
󰊤⚠ 󰸏✗
```

## Color Coding

The plugin automatically changes colors based on status:

- **Normal** - Default colors (all services operational)
- **Warning** - Warning colors (minor issues detected)
- **Critical** - Error colors (major outages detected)

## Performance

- **Caching**: Status is cached for 5 minutes by default
- **Timeout**: Requests timeout after 5 seconds
- **Fallback**: Uses grep parsing when `jq` is not available

## Dependencies

### Required
- `curl` - For API requests

### Optional
- `jq` - For better JSON parsing (recommended)

## Troubleshooting

### No Status Displayed

Check if providers are spelled correctly:
```bash
# Valid provider names (lowercase)
aws, gcp, cloudflare, vercel, netlify, digitalocean, github, discord
```

### Slow Updates

Reduce cache TTL for more frequent updates:
```bash
set -g @powerkit_plugin_cloudstatus_cache_ttl "60"  # 1 minute
```

### Network Issues

Increase timeout for slow connections:
```bash
set -g @powerkit_plugin_cloudstatus_timeout "10"
```
