# Docker Plugin

Display Docker container status in your status bar.

## Overview

The Docker plugin shows the number of running and stopped Docker containers. Essential for developers and DevOps engineers monitoring containerized applications.

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@theme_plugin_docker_icon` | `` | Default icon |
| `@theme_plugin_docker_accent_color` | `blue7` | Default accent color |
| `@theme_plugin_docker_accent_color_icon` | `blue0` | Default icon accent color |
| `@theme_plugin_docker_cache_ttl` | `10` | Cache time in seconds |

**Output format:** `running ⏹stopped`

## Configuration Examples

### Basic Setup

```bash
set -g @theme_plugins 'docker'
```

### Custom Icon and Colors

```bash
# Alternative icons
set -g @theme_plugin_docker_icon '🐳'
set -g @theme_plugin_docker_accent_color 'blue'
```

### Update Frequency

```bash
# More frequent updates
set -g @theme_plugin_docker_cache_ttl 5

# Less frequent (save resources)
set -g @theme_plugin_docker_cache_ttl 30
```

## Output Format

Displays running container count:

```
 3        # 3 containers running
 12       # 12 containers running
 0        # No containers running
```

## Platform Support

| Platform | Status | Requirements |
|----------|--------|--------------|
| macOS | ✅ Full | Docker Desktop |
| Linux | ✅ Full | Docker Engine |
| Windows (WSL) | ✅ Full | Docker Desktop + WSL2 |

### Installation

```bash
# macOS
# Install Docker Desktop from docker.com

# Ubuntu/Debian
sudo apt install docker.io

# Fedora/RHEL
sudo dnf install docker

# Arch
sudo pacman -S docker
```

### Permissions

Ensure your user can run Docker commands without `sudo`:

```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Log out and back in, or run:
newgrp docker
```

## Detection Logic

The plugin runs:
```bash
docker ps -q 2>/dev/null | wc -l
```

This counts running containers (not stopped containers).

## Complete Example

```bash
# Enable Docker monitoring
set -g @theme_plugins 'datetime,git,docker,kubernetes,cpu,memory'

# Custom Docker icon
set -g @theme_plugin_docker_icon '🐳 '

# Blue accent color
set -g @theme_plugin_docker_accent_color 'blue'

# Update every 3 seconds
set -g @theme_plugin_docker_cache_ttl 3
```

## Use Cases

### Development
Monitor dev containers while coding:
```bash
set -g @theme_plugins 'git,docker,cpu,memory'
```

### DevOps
Track containers alongside Kubernetes:
```bash
set -g @theme_plugins 'docker,kubernetes,git,hostname'
```

### Microservices
Monitor multiple containerized services:
```bash
set -g @theme_plugin_docker_cache_ttl 2  # Fast updates
set -g @theme_plugins 'docker,network,cpu,memory'
```

## Troubleshooting

### Docker count shows 0 (but containers running)

1. **Verify containers are running**:
   ```bash
   docker ps
   ```

2. **Check Docker daemon**:
   ```bash
   docker info
   ```

3. **Test plugin directly**:
   ```bash
   ~/.tmux/plugins/tmux-tokyo-night/src/plugin/docker.sh
   ```

4. **Check permissions**:
   ```bash
   # Should work without sudo
   docker ps
   
   # If not, add user to docker group
   sudo usermod -aG docker $USER
   ```

### Permission denied

```
Got permission denied while trying to connect to the Docker daemon socket
```

**Solution**:
```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Restart session or run
newgrp docker
```

### Docker not responding

- **macOS**: Ensure Docker Desktop is running
- **Linux**: Check Docker service: `sudo systemctl status docker`
- **All**: Verify Docker is installed: `which docker`

### Count not updating

- **Cache TTL**: Wait for cache to expire
- **Containers starting/stopping**: Reduce `cache_ttl` for faster updates
- **Manual refresh**: `tmux source ~/.tmux.conf`

## Container States

The plugin counts only **running** containers. It does NOT count:
- ❌ Stopped containers
- ❌ Paused containers
- ❌ Exited containers
- ❌ Created but not started containers

To see all containers:
```bash
docker ps -a
```

## Performance

- **Update frequency**: Configurable via `cache_ttl` (default: 5s)
- **Cache**: Cached to avoid constant Docker API calls
- **CPU impact**: Low (simple `docker ps` command)
- **Docker impact**: Minimal query to Docker daemon

## Advanced Usage

### Combined with Docker Commands

Monitor containers while using tmux for Docker management:

```bash
# In one pane: monitor logs
docker logs -f my-container

# In another pane: see container count in status bar
# Status bar shows running count automatically
```

### Container Orchestration

Use with docker-compose:
```bash
# Start services
docker-compose up -d

# Watch container count update in status bar
```

## Tips

1. **Zero indicator**: When count is 0, consider if containers should be running
2. **Expected count**: Know your typical container count for quick anomaly detection
3. **Fast updates**: Set `cache_ttl` to 2-3s for responsive monitoring
4. **Combine with memory**: High container count + high memory can indicate issues
5. **Docker Desktop**: Ensure Docker Desktop is running on macOS/Windows

## Future Enhancements

Potential additions (not currently implemented):
- Show stopped container count
- Display container health status
- Show specific container names
- Color coding by container status

## Related

- [Kubernetes Plugin](Kubernetes) - Monitor K8s resources
- [Git Plugin](Git) - Display Git branch
- [CPU Plugin](CPU) - Monitor CPU usage
- [Memory Plugin](Memory) - Monitor RAM usage
- [Hostname Plugin](Hostname) - Display current host
