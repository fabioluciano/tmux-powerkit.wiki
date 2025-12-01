# Kubernetes Plugin

Monitor Kubernetes cluster context and namespace in your status bar.

## Overview

The Kubernetes plugin displays your current kubectl context and namespace. Essential for DevOps engineers and developers working with multiple Kubernetes clusters. Includes interactive selectors for quick context/namespace switching.

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@theme_plugin_kubernetes_icon` | `󰛾` | Default icon |
| `@theme_plugin_kubernetes_accent_color` | `blue7` | Default accent color |
| `@theme_plugin_kubernetes_accent_color_icon` | `blue0` | Default icon accent color |
| `@theme_plugin_kubernetes_display_mode` | `connected` | Display mode: `always`, `connected`, `context` |
| `@theme_plugin_kubernetes_show_namespace` | `false` | Show namespace |
| `@theme_plugin_kubernetes_connectivity_timeout` | `2` | Timeout for connectivity check (seconds) |
| `@theme_plugin_kubernetes_connectivity_cache_ttl` | `120` | Cache TTL for connectivity check |
| `@theme_plugin_kubernetes_cache_ttl` | `30` | Cache time in seconds |
| `@theme_plugin_kubernetes_context_selector_key` | `K` | Keybinding for context selector |
| `@theme_plugin_kubernetes_context_selector_width` | `50%` | Popup width |
| `@theme_plugin_kubernetes_context_selector_height` | `50%` | Popup height |
| `@theme_plugin_kubernetes_namespace_selector_key` | `N` | Keybinding for namespace selector |
| `@theme_plugin_kubernetes_namespace_selector_width` | `50%` | Popup width |
| `@theme_plugin_kubernetes_namespace_selector_height` | `50%` | Popup height |

## Configuration Examples

### Basic Setup

```bash
set -g @theme_plugins 'kubernetes'
```

### Show Namespace

```bash
# Display context and namespace
set -g @theme_plugin_kubernetes_show_namespace 'true'
```

### Display Modes

```bash
# Always show (even when disconnected)
set -g @theme_plugin_kubernetes_display_mode 'always'

# Show only when connected to cluster (default)
set -g @theme_plugin_kubernetes_display_mode 'connected'

# Show only context name
set -g @theme_plugin_kubernetes_display_mode 'context'
```

### Interactive Selectors

```bash
# Change context selector keybinding (default: prefix + K)
set -g @theme_plugin_kubernetes_context_selector_key 'C'

# Change namespace selector keybinding (default: prefix + N)
set -g @theme_plugin_kubernetes_namespace_selector_key 'S'

# Adjust popup size
set -g @theme_plugin_kubernetes_context_selector_width '60%'
set -g @theme_plugin_kubernetes_context_selector_height '60%'
```

### Connectivity Settings

```bash
# Adjust connectivity timeout
set -g @theme_plugin_kubernetes_connectivity_timeout '3'

# Adjust connectivity cache
set -g @theme_plugin_kubernetes_connectivity_cache_ttl '180'
```

### Custom Icon

```bash
# Alternative icons
set -g @theme_plugin_kubernetes_icon '⎈'
set -g @theme_plugin_kubernetes_accent_color 'blue'
```

## Output Format

Displays context and namespace:

```
☸ prod/default           # Production cluster, default namespace
☸ staging/app           # Staging cluster, app namespace
☸ minikube/kube-system  # Local minikube, kube-system namespace
☸ dev                   # Dev cluster (default namespace implied)
```

## Interactive Keybindings

The Kubernetes plugin includes **interactive selectors**:

| Keybinding | Action | Description |
|------------|--------|-------------|
| `prefix + K` | Context selector | Choose kubectl context |
| `prefix + N` | Namespace selector | Choose namespace in current context |

### Context Selector (`prefix + K`)

Opens an interactive menu to switch contexts:

```
┌─ Select Kubernetes Context ─────────┐
│ > prod                               │
│   staging                            │
│   dev                                │
│   minikube                           │
└──────────────────────────────────────┘
```

Use arrow keys to navigate, Enter to select.

### Namespace Selector (`prefix + N`)

Opens an interactive menu to switch namespaces:

```
┌─ Select Kubernetes Namespace ────────┐
│ > default                            │
│   kube-system                        │
│   app                                │
│   monitoring                         │
└──────────────────────────────────────┘
```

## Platform Support

| Platform | Status | Requirements |
|----------|--------|--------------|
| macOS | ✅ Full | kubectl installed |
| Linux | ✅ Full | kubectl installed |
| Windows (WSL) | ✅ Full | kubectl in WSL |

### Installation

```bash
# macOS (Homebrew)
brew install kubectl

# Linux (snap)
sudo snap install kubectl --classic

# Linux (binary)
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

# Verify
kubectl version --client
```

## Configuration Files

The plugin reads from:
- `~/.kube/config` - Default kubeconfig file
- `$KUBECONFIG` - Environment variable (if set)

## Complete Example

```bash
# Enable Kubernetes monitoring
set -g @theme_plugins 'datetime,git,docker,kubernetes,hostname'

# Custom K8s icon
set -g @theme_plugin_kubernetes_icon '⎈ '

# Blue accent color
set -g @theme_plugin_kubernetes_accent_color 'blue'

# Update every 3 seconds
set -g @theme_plugin_kubernetes_cache_ttl 3

# Interactive keybindings are automatically enabled
```

## Use Cases

### Multi-Cluster Management
Switch between prod, staging, dev:
```bash
set -g @theme_plugins 'kubernetes,git,docker'
set -g @theme_plugin_kubernetes_cache_ttl 2  # Fast updates
```

**Workflow:**
1. Press `prefix + K` to switch context
2. Press `prefix + N` to switch namespace
3. Status bar updates automatically

### Microservices Development
Monitor namespace while developing:
```bash
set -g @theme_plugins 'kubernetes,git,docker,cpu,memory'
```

### DevOps Operations
Essential cluster awareness:
```bash
set -g @theme_plugins 'kubernetes,hostname,git,datetime'
```

## Troubleshooting

### Kubernetes info not showing

1. **Verify kubectl is installed**:
   ```bash
   which kubectl
   kubectl version --client
   ```

2. **Check kubeconfig exists**:
   ```bash
   ls -la ~/.kube/config
   kubectl config view
   ```

3. **Test current context**:
   ```bash
   kubectl config current-context
   ```

4. **Test plugin directly**:
   ```bash
   ~/.tmux/plugins/tmux-tokyo-night/src/plugin/kubernetes.sh
   ```

### Context not updating after switching

- **Cache TTL**: Wait for cache to expire (default: 5s)
- **Reduce TTL**: Set to 1-2s for immediate updates
- **Manual refresh**: `tmux source ~/.tmux.conf`

### Interactive selectors not working

1. **Verify kubectl works**:
   ```bash
   kubectl config get-contexts
   kubectl get namespaces
   ```

2. **Check keybindings**:
   ```bash
   tmux list-keys | grep kubernetes
   ```

3. **Ensure plugin is enabled**:
   ```bash
   tmux show-options -g | grep kubernetes
   ```

### Shows wrong namespace

- **Namespace persistence**: kubectl saves namespace per context
- **Check config**: `kubectl config view --minify`
- **Set namespace**: `kubectl config set-context --current --namespace=<name>`

## Safety Features

### Production Warning

When working with production clusters, the plugin helps prevent mistakes:

```
☸ prod/default    # Clear visual reminder you're in production
```

**Best Practice**: Use color coding (e.g., red accent for prod) to make it obvious:

```bash
# Production tmux config
set -g @theme_plugin_kubernetes_accent_color 'red'
```

## Performance

- **Update frequency**: Configurable via `cache_ttl` (default: 5s)
- **Cache**: Cached to avoid constant kubectl calls
- **CPU impact**: Low (simple config file read)
- **Network impact**: None (reads local kubeconfig only)

## Advanced Usage

### KUBECONFIG Environment Variable

Support for multiple kubeconfig files:

```bash
export KUBECONFIG=~/.kube/config:~/.kube/prod-config:~/.kube/dev-config
```

The plugin respects `$KUBECONFIG` and shows the active context.

### Context Aliases

Use kubectl context aliases for cleaner display:

```bash
kubectl config rename-context very-long-cluster-name-here prod
```

Now shows: `☸ prod/default` instead of long name.

## Context Management

### Quick Commands

```bash
# List all contexts
kubectl config get-contexts

# Switch context (via CLI)
kubectl config use-context staging

# Or use interactive selector (via tmux)
prefix + K

# Set default namespace
kubectl config set-context --current --namespace=app

# Or use interactive selector
prefix + N
```

## Tips

1. **Use selectors**: Interactive menus are faster than typing commands
2. **Color code**: Use different accent colors for different environments
3. **Fast updates**: Set `cache_ttl` to 2s when frequently switching
4. **Context awareness**: Prevents accidental prod commands in wrong cluster
5. **Combine with Git**: See both code branch and K8s cluster together
6. **Namespace shortcuts**: Create aliases for common namespaces

## Related

- [Docker Plugin](Docker) - Monitor containers
- [Git Plugin](Git) - Display Git branch
- [Hostname Plugin](Hostname) - Show current host
- [Interactive Keybindings](Interactive-Keybindings) - Full list of interactive features
