# Plugin: docker

Display the status of Docker or Podman containers without blocking the status bar.

## Requirements

| Property | Value |
|----------|-------|
| **Platform** | macOS, Linux, BSD, WSL |
| **Dependencies** | Docker or Podman CLI and an accessible daemon |
| **Content Type** | dynamic |
| **Presence** | conditional |

The plugin automatically chooses Docker first, then Podman. It is hidden when neither runtime is available, the daemon cannot be queried, or no containers are running (unless `show_when_empty` is enabled).

## Quick Start

```bash
set -g @powerkit_plugins "docker"
```

## Configuration

```bash
set -g @powerkit_plugin_docker_runtime "auto"
set -g @powerkit_plugin_docker_show_stopped "false"
set -g @powerkit_plugin_docker_show_when_empty "false"
set -g @powerkit_plugin_docker_cache_ttl "10"
```

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_docker_runtime` | `auto` | `auto`, `docker`, or `podman` |
| `@powerkit_plugin_docker_show_stopped` | `false` | Include stopped container count in the text |
| `@powerkit_plugin_docker_show_when_empty` | `false` | Show `0 running` instead of hiding |
| `@powerkit_plugin_docker_cache_ttl` | `10` | Cache duration in seconds |

The default icon is the Docker Nerd Font glyph (`󰡨`).

## States and Health

| Condition | State | Health |
|-----------|-------|--------|
| Runtime or daemon unavailable | `inactive` | N/A |
| Containers running, healthy | `active` | `good` |
| Stopped containers shown | `active` | `warning` |
| Unhealthy container | `active` | `error` |

The collector times out runtime commands after three seconds. `plugin_render()` only formats cached collection data and never invokes Docker or Podman.
