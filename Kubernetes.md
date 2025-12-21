# Kubernetes Plugin

Display current Kubernetes context and namespace with intelligent connectivity checking.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `kubectl` | Yes | Kubernetes command-line tool |
| `fzf` | No | Fuzzy finder for interactive selectors (optional) |

## Basic Usage

```bash
set -g @powerkit_plugins 'kubernetes'
```

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_kubernetes_icon` | `󰠳` | Kubernetes icon |
| `@powerkit_plugin_kubernetes_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_kubernetes_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_kubernetes_display_mode` | `connected` | Mode: `always`, `connected` |
| `@powerkit_plugin_kubernetes_show_namespace` | `false` | Show namespace alongside context |
| `@powerkit_plugin_kubernetes_connectivity_timeout` | `2` | Timeout for connectivity check (s) |
| `@powerkit_plugin_kubernetes_connectivity_cache_ttl` | `120` | Connectivity cache TTL (s) |
| `@powerkit_plugin_kubernetes_cache_ttl` | `60` | Context/namespace cache TTL (s) |
| `@powerkit_plugin_kubernetes_context_selector_key` | `C-g` | Context selector keybinding |
| `@powerkit_plugin_kubernetes_context_selector_width` | `50%` | Selector popup width |
| `@powerkit_plugin_kubernetes_context_selector_height` | `50%` | Selector popup height |
| `@powerkit_plugin_kubernetes_namespace_selector_key` | `C-s` | Namespace selector keybinding |
| `@powerkit_plugin_kubernetes_namespace_selector_width` | `50%` | Namespace popup width |
| `@powerkit_plugin_kubernetes_namespace_selector_height` | `50%` | Namespace popup height |

## Configuration Examples

### Icon

```bash
set -g @powerkit_plugin_kubernetes_icon ''
```

### Display Mode

```bash
# always - Always show context (default: off)
# connected - Only show when cluster is reachable
set -g @powerkit_plugin_kubernetes_display_mode 'connected'
```

### Namespace Display

```bash
# Show namespace alongside context
set -g @powerkit_plugin_kubernetes_show_namespace 'true'
```

### Colors

```bash
# Normal state
set -g @powerkit_plugin_kubernetes_accent_color 'secondary'
set -g @powerkit_plugin_kubernetes_accent_color_icon 'active'
```

### Connectivity Settings

```bash
# Timeout for cluster connectivity check (seconds)
set -g @powerkit_plugin_kubernetes_connectivity_timeout '2'

# Cache TTL for connectivity status (seconds)
set -g @powerkit_plugin_kubernetes_connectivity_cache_ttl '120'
```

### Cache

```bash
# Cache TTL for context/namespace info (seconds)
set -g @powerkit_plugin_kubernetes_cache_ttl '60'
```

### Interactive Selectors

```bash
# Keybinding to open context selector (prefix + key)
set -g @powerkit_plugin_kubernetes_context_selector_key 'C-g'

# Context selector popup dimensions
set -g @powerkit_plugin_kubernetes_context_selector_width '50%'
set -g @powerkit_plugin_kubernetes_context_selector_height '50%'

# Keybinding to open namespace selector (prefix + key)
set -g @powerkit_plugin_kubernetes_namespace_selector_key 'C-s'

# Namespace selector popup dimensions
set -g @powerkit_plugin_kubernetes_namespace_selector_width '50%'
set -g @powerkit_plugin_kubernetes_namespace_selector_height '50%'
```

## Behavior

The plugin:

1. Reads the current context directly from `~/.kube/config` (or `$KUBECONFIG`)
2. Optionally checks cluster connectivity using `kubectl cluster-info`
3. Shows context name (and optionally namespace)
4. Provides interactive selectors for switching context/namespace

**When cluster unreachable (in `connected` mode):** Plugin is hidden

## Platform Support

| Platform | Support | Notes |
|----------|---------|-------|
| Linux | ✅ | Requires kubectl for connectivity check |
| macOS | ✅ | Requires kubectl for connectivity check |
| WSL | ✅ | Requires kubectl for connectivity check |

## Example Configurations

### Show Context Only

```bash
set -g @powerkit_plugins 'kubernetes'
set -g @powerkit_plugin_kubernetes_display_mode 'always'
set -g @powerkit_plugin_kubernetes_show_namespace 'false'
```

### Show Context and Namespace

```bash
set -g @powerkit_plugins 'kubernetes'
set -g @powerkit_plugin_kubernetes_show_namespace 'true'
```

### Production Safety (Connected Mode)

```bash
# Only show when actually connected to cluster
set -g @powerkit_plugin_kubernetes_display_mode 'connected'
set -g @powerkit_plugin_kubernetes_connectivity_timeout '3'
set -g @powerkit_plugin_kubernetes_connectivity_cache_ttl '60'
```

### Quick Switching Selectors

```bash
# Context selector: prefix + Ctrl-g
set -g @powerkit_plugin_kubernetes_context_selector_key 'C-g'

# Namespace selector: prefix + Ctrl-s
set -g @powerkit_plugin_kubernetes_namespace_selector_key 'C-s'
```

## All Options

| Option | Default | Description |
|--------|---------|-------------|
| `icon` | `` | Kubernetes icon |
| `accent_color` | `secondary` | Content background color |
| `accent_color_icon` | `active` | Icon background color |
| `display_mode` | `connected` | `always` or `connected` |
| `show_namespace` | `false` | Show namespace in display |
| `connectivity_timeout` | `2` | Timeout for connectivity check (seconds) |
| `connectivity_cache_ttl` | `120` | Connectivity status cache time |
| `cache_ttl` | `60` | Context/namespace cache time |
| `context_selector_key` | `C-g` | Keybinding for context selector |
| `context_selector_width` | `50%` | Context selector popup width |
| `context_selector_height` | `50%` | Context selector popup height |
| `namespace_selector_key` | `C-s` | Keybinding for namespace selector |
| `namespace_selector_width` | `50%` | Namespace selector popup width |
| `namespace_selector_height` | `50%` | Namespace selector popup height |

## Display Modes

| Mode | Description |
|------|-------------|
| `always` | Always show context (even if cluster unreachable) |
| `connected` | Only show when cluster connectivity is confirmed |

## Interactive Features

### Context Selector

Press `prefix + Ctrl-g` (default) to open an interactive context selector:
- Lists all available contexts from kubeconfig
- Use arrow keys or type to filter
- Press Enter to switch context

### Namespace Selector

Press `prefix + Ctrl-s` (default) to open an interactive namespace selector:
- Lists all namespaces in current cluster
- Use arrow keys or type to filter
- Press Enter to switch namespace

## Prerequisites for Keybindings

The interactive keybindings are only set up when the following conditions are met:

1. `kubectl` is installed and available in PATH
2. Kubeconfig file exists (at `$KUBECONFIG` or `~/.kube/config`)
3. At least one context is configured in the kubeconfig

If these prerequisites are not met, the keybindings will not be registered, even if configured in your tmux.conf.
