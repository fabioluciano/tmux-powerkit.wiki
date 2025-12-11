# CloudStatus Plugin

Monitor the status of multiple cloud providers and services in your tmux status bar.

## Overview

The CloudStatus plugin monitors service status for major cloud providers, CDNs, development tools, and other services through their public status pages. It provides visual indicators when services experience outages or degraded performance.

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_cloudstatus_providers` | `aws,azure,gcp,cloudflare,github,gitlab,heroku,oracle,ibm` | Comma-separated list of providers to monitor |
| `@powerkit_plugin_cloudstatus_format` | `icon_symbol` | Display format: `icon_symbol`, `name_symbol`, `icon_only` |
| `@powerkit_plugin_cloudstatus_separator` | ` ` | Separator between multiple providers |
| `@powerkit_plugin_cloudstatus_symbols` | `simple` | Symbol set: `simple` or `emoji` |
| `@powerkit_plugin_cloudstatus_timeout` | `5` | API request timeout in seconds |
| `@powerkit_plugin_cloudstatus_cache_ttl` | `300` | Cache duration in seconds (5 minutes) |
| `@powerkit_plugin_cloudstatus_issues_only` | `false` | Only show providers with issues/outages |
| `@powerkit_plugin_cloudstatus_warning_threshold` | `0` | Minimum severity level: 0=all, 1=minor+, 2=major+, 3=critical only |
| `@powerkit_plugin_cloudstatus_critical_threshold` | `0` | Threshold for critical styling (0=disabled) |

## Supported Providers

### Major Cloud Providers
- `aws` - Amazon Web Services
- `azure` - Microsoft Azure
- `gcp` - Google Cloud Platform
- `ibm` - IBM Cloud
- `oracle` - Oracle Cloud Infrastructure

### CDN & Infrastructure
- `cloudflare` - Cloudflare

### Platform as a Service
- `heroku` - Heroku
- `vercel` - Vercel
- `netlify` - Netlify
- `digitalocean` - DigitalOcean
- `linode` - Linode

### Development Tools
- `github` - GitHub
- `gitlab` - GitLab

### Monitoring & Analytics
- `datadog` - Datadog

### Communication
- `discord` - Discord

## Status Indicators

### Simple Symbols (default)
- `✓` - Operational
- `⚠` - Minor issues
- `⚠⚠` - Major issues
- `✗` - Critical outage
- `🔧` - Maintenance
- `?` - Unknown status

### Emoji Symbols
- `✅` - Operational
- `⚠️` - Minor issues
- `🟡` - Major issues
- `🔴` - Critical outage
- `🔧` - Maintenance
- `❓` - Unknown status

## Display Formats

### Icon + Symbol (`icon_symbol`)
Shows provider icon followed by status symbol:
```
󰸏✓ 󱇶✓ 󰸝⚠
```

### Name + Symbol (`name_symbol`)
Shows provider name followed by status symbol:
```
AWS✓ GCP✓ CF⚠
```

### Icon Only (`icon_only`)
Shows only status symbol:
```
✓ ✓ ⚠
```

## Usage Examples

### Basic Setup
Monitor major cloud providers:
```bash
set -g @powerkit_plugin_cloudstatus_providers "aws,azure,gcp,cloudflare"
```

### Comprehensive Monitoring
Monitor major cloud providers with emoji symbols:
```bash
set -g @powerkit_plugin_cloudstatus_providers "aws,azure,gcp,oracle,ibm,cloudflare,github,gitlab"
set -g @powerkit_plugin_cloudstatus_symbols "emoji"
set -g @powerkit_plugin_cloudstatus_separator " | "
```

### Development Stack
Monitor development and deployment services:
```bash
set -g @powerkit_plugin_cloudstatus_providers "github,gitlab,vercel,netlify,heroku"
set -g @powerkit_plugin_cloudstatus_format "name_symbol"
```

### Infrastructure Focus
Monitor core infrastructure and international cloud services:
```bash
set -g @powerkit_plugin_cloudstatus_providers "aws,azure,gcp,cloudflare,oracle,ibm"
set -g @powerkit_plugin_cloudstatus_cache_ttl "120"  # More frequent updates
```

### Compact Display
Minimal status display:
```bash
set -g @powerkit_plugin_cloudstatus_providers "aws,azure,gcp,github"
set -g @powerkit_plugin_cloudstatus_format "icon_only"
set -g @powerkit_plugin_cloudstatus_separator ""
```

## Color Coding

The plugin automatically changes colors based on the severity of issues:

- **Normal** - Default colors (all services operational)
- **Warning** - Yellow/orange colors (minor issues detected)  
- **Critical** - Red colors (major outages detected)

## Issues Only Mode

When `issues_only` is enabled, the plugin will:
- Only display providers that have active issues or outages
- Hide providers that are operational (no green checkmarks)
- Use accent colors to indicate severity levels
- Show a clean, minimal display focusing on problems

This mode is perfect for monitoring dashboards where you only want to see what needs attention.

## Severity Filtering

Use thresholds to filter by severity level:

### Threshold Levels
- **0** = Show all issues (default)
- **1** = Show minor issues and above (minor, major, critical)
- **2** = Show major issues and above (major, critical)  
- **3** = Show only critical issues

### Examples
```bash
# Show only major and critical issues
set -g @powerkit_plugin_cloudstatus_warning_threshold "2"

# Show only critical issues
set -g @powerkit_plugin_cloudstatus_warning_threshold "3"

# Disable filtering (show all issues when issues_only=true)
set -g @powerkit_plugin_cloudstatus_warning_threshold "0"
```

## Performance Considerations

- **Caching**: Status is cached for 5 minutes by default to reduce API calls
- **Timeout**: Requests timeout after 5 seconds to prevent blocking
- **Parallel**: Multiple providers are checked efficiently
- **Fallback**: Uses fallback parsing when `jq` is not available

## Dependencies

### Required
- `curl` - For API requests

### Optional
- `jq` - For better JSON parsing (recommended)

## API Sources

The plugin uses official status APIs from each provider:
- Most services use StatusPage.io API format
- AWS uses custom health dashboard API
- GCP uses incidents.json endpoint
- Heroku uses custom status API

## Troubleshooting

### No Status Displayed
Check if providers are spelled correctly:
```bash
# Valid provider names (case-sensitive)
aws, azure, gcp, cloudflare, github, gitlab, heroku, oracle, ibm, etc.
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

### Missing Icons
Some terminals may not display all Unicode icons. Use simple format:
```bash
set -g @powerkit_plugin_cloudstatus_format "name_symbol"
```

## Example Configurations

### Startup/SaaS Monitoring
```bash
set -g @powerkit_plugin_cloudstatus_providers "aws,gcp,vercel,heroku,github"
set -g @powerkit_plugin_cloudstatus_format "icon_symbol"
set -g @powerkit_plugin_cloudstatus_symbols "emoji"
```

### Enterprise Monitoring
```bash
set -g @powerkit_plugin_cloudstatus_providers "aws,azure,gcp,oracle,ibm,datadog"
set -g @powerkit_plugin_cloudstatus_format "name_symbol"
set -g @powerkit_plugin_cloudstatus_separator " | "
```

### Developer Workflow
```bash
set -g @powerkit_plugin_cloudstatus_providers "github,gitlab,vercel,netlify,heroku"
set -g @powerkit_plugin_cloudstatus_cache_ttl "180"  # 3 minutes
```

### Global Cloud Infrastructure
```bash
set -g @powerkit_plugin_cloudstatus_providers "aws,azure,gcp,oracle,ibm,cloudflare"
set -g @powerkit_plugin_cloudstatus_format "icon_symbol"
set -g @powerkit_plugin_cloudstatus_separator ""
```

### Issues Only Mode (Clean Dashboard)
```bash
set -g @powerkit_plugin_cloudstatus_providers "aws,azure,gcp,github,gitlab,heroku"
set -g @powerkit_plugin_cloudstatus_issues_only "true"
set -g @powerkit_plugin_cloudstatus_format "name_symbol"
set -g @powerkit_plugin_cloudstatus_separator " "
```

This will only show providers with active issues:
- Normal: *(nothing displayed)*
- With issues: `GitHub Azure` (colored based on severity)

### Severity Filtering (Critical Only)
```bash
set -g @powerkit_plugin_cloudstatus_providers "aws,azure,gcp,github,gitlab"
set -g @powerkit_plugin_cloudstatus_issues_only "true"
set -g @powerkit_plugin_cloudstatus_warning_threshold "3"
set -g @powerkit_plugin_cloudstatus_format "name_symbol"
```

This will only show providers with critical outages:
- Minor/Major issues: *(hidden)*
- Critical outages: `GitHub` (red color)

### Major Issues and Above
```bash
set -g @powerkit_plugin_cloudstatus_warning_threshold "2"
```

This shows major and critical issues, but hides minor problems.
