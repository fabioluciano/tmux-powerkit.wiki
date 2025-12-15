# Interactive Keybindings

PowerKit includes several interactive features accessible via keybindings. All keybindings use the `Alt` modifier by default to avoid conflicts with tmux's built-in bindings.

## Available Keybindings

| Keybinding | Feature | Plugin |
|------------|---------|--------|
| `prefix + Alt-?` | Options viewer | Core |
| `prefix + Alt-b` | Keybindings viewer | Core |
| `prefix + Alt-r` | Clear all caches | Core |
| `prefix + Alt-a` | Audio input selector | audiodevices |
| `prefix + Alt-s` | Audio output selector | audiodevices |
| `prefix + Alt-k` | Kubernetes context selector | kubernetes |
| `prefix + Alt-j` | Kubernetes namespace selector | kubernetes |
| `prefix + Alt-t` | Terraform workspace selector | terraform |

## Core Features

### Options Viewer (`prefix + Alt-?`)

Browse all available PowerKit options in a searchable popup:

- Shows all `@powerkit_*` options
- Displays current values and defaults
- Filterable with fzf

**Configuration:**
```bash
set -g @powerkit_options_key 'M-?'
set -g @powerkit_options_width '80%'
set -g @powerkit_options_height '80%'
```

### Keybindings Viewer (`prefix + Alt-b`)

View all tmux keybindings in a searchable popup:

- Shows prefix and non-prefix bindings
- Filterable with fzf
- Color-coded by category

**Configuration:**
```bash
set -g @powerkit_keybindings_key 'M-b'
set -g @powerkit_keybindings_width '80%'
set -g @powerkit_keybindings_height '80%'
```

### Cache Cleaner (`prefix + Alt-r`)

Instantly clear all plugin caches for a fresh status update:

- Removes all cached data
- Forces immediate refresh
- Useful after system changes

**Configuration:**
```bash
set -g @powerkit_plugin_cache_clear_key 'M-r'
```

## Audio Device Selection

### Input Device Selector (`prefix + Alt-a`)

Select audio input device (microphone):

- Lists all available input devices
- Shows current selection (marked with ●)
- Instant switch on selection

**Requirements:**
- Linux: `pactl` (PulseAudio/PipeWire)
- macOS: `SwitchAudioSource`

**Configuration:**
```bash
set -g @powerkit_plugin_audiodevices_input_key 'M-a'
```

### Output Device Selector (`prefix + Alt-s`)

Select audio output device (speakers/headphones):

- Lists all available output devices
- Shows current selection (marked with ●)
- Instant switch on selection

**Configuration:**
```bash
set -g @powerkit_plugin_audiodevices_output_key 'M-s'
```

**Note:** Audio keybindings work even when `@powerkit_plugin_audiodevices_show 'off'`.

## Kubernetes Navigation

### Context Selector (`prefix + Alt-k`)

Switch Kubernetes contexts:

- Lists all available contexts from kubeconfig
- Shows current context
- Instant switch on selection
- Works even if current cluster is down

**Requirements:**
- `kubectl` installed
- Valid kubeconfig

**Configuration:**
```bash
set -g @powerkit_plugin_kubernetes_context_selector_key 'M-k'
set -g @powerkit_plugin_kubernetes_context_selector_width '50%'
set -g @powerkit_plugin_kubernetes_context_selector_height '50%'
```

### Namespace Selector (`prefix + Alt-j`)

Switch Kubernetes namespaces:

- Lists namespaces in current context
- Shows current namespace
- Requires cluster connectivity
- Shows error via toast if cluster is unreachable

**Configuration:**
```bash
set -g @powerkit_plugin_kubernetes_namespace_selector_key 'M-j'
set -g @powerkit_plugin_kubernetes_namespace_selector_width '50%'
set -g @powerkit_plugin_kubernetes_namespace_selector_height '50%'
```

## Terraform/OpenTofu Navigation

### Workspace Selector (`prefix + Alt-t`)

Switch Terraform/OpenTofu workspaces:

- Lists all available workspaces in current directory
- Shows current workspace (marked with ●)
- Option to create new workspace
- Automatically clears cache after switching
- Refreshes status bar immediately

**Requirements:**
- `terraform` or `tofu` installed
- Must be in a directory with `.tf` files or `.terraform` folder

**Configuration:**
```bash
set -g @powerkit_plugin_terraform_workspace_key 'M-t'
```

**Note:** Only works when inside a Terraform/OpenTofu project directory.

## Customizing Keybindings

### Changing Keys

To change any keybinding, set the corresponding option:

```bash
# Change options viewer to 'h' instead of 'Alt-?'
set -g @powerkit_options_key 'h'

# Change kubernetes context to 'C-k' (Ctrl+k)
set -g @powerkit_plugin_kubernetes_context_selector_key 'C-k'
```

### Key Notation

| Notation | Meaning | Example |
|----------|---------|---------|
| `M-x` | Alt + x | `M-k` = Alt+k |
| `C-x` | Ctrl + x | `C-k` = Ctrl+k |
| `S-x` | Shift + x | `S-k` = Shift+k |
| `x` | Just x | `k` = k |

### Disabling Keybindings

Set the key to empty string to disable:

```bash
# Disable options viewer keybinding
set -g @powerkit_options_key ''

# Disable kubernetes selectors
set -g @powerkit_plugin_kubernetes_context_selector_key ''
set -g @powerkit_plugin_kubernetes_namespace_selector_key ''
```

### Popup Dimensions

Adjust popup size for your terminal:

```bash
# Wider popups
set -g @powerkit_options_width '90%'
set -g @powerkit_options_height '90%'

# Smaller kubernetes selectors
set -g @powerkit_plugin_kubernetes_context_selector_width '40%'
set -g @powerkit_plugin_kubernetes_context_selector_height '40%'
```

## Dependencies

| Feature | Linux | macOS |
|---------|-------|-------|
| Options/Keybindings viewer | `fzf` | `fzf` |
| Audio device selector | `pactl`, `fzf` | `SwitchAudioSource`, `fzf` |
| Kubernetes selectors | `kubectl`, `fzf` | `kubectl`, `fzf` |
| Terraform workspace selector | `terraform` or `tofu` | `terraform` or `tofu` |

### Installing fzf

```bash
# macOS
brew install fzf

# Ubuntu/Debian
apt install fzf

# Arch
pacman -S fzf

# Fedora
dnf install fzf
```

## Troubleshooting

### Popup Not Appearing

1. Ensure tmux version supports `display-popup` (3.2+)
2. Check if `fzf` is installed
3. Verify keybinding isn't conflicting with another binding
4. Use `prefix + Alt-b` to see all current bindings

### Audio Selector Not Working

1. Check if required tool is installed (`pactl` or `SwitchAudioSource`)
2. Verify audio service is running
3. Check `prefix + Alt-?` to see current key binding

### Kubernetes Selector Shows Error

1. Ensure `kubectl` is installed
2. Check kubeconfig is valid: `kubectl config get-contexts`
3. For namespace selector, verify cluster is reachable

### Keybinding Conflicts

If a keybinding doesn't work, it may conflict with tmux defaults or other plugins:

1. Check conflicts: `tmux list-keys | grep <key>`
2. Change the PowerKit keybinding to a different key
3. Or unbind the conflicting key: `unbind <key>`

## Example Configuration

```bash
# Core keybindings (using Alt modifier)
set -g @powerkit_options_key 'M-?'
set -g @powerkit_keybindings_key 'M-b'
set -g @powerkit_plugin_cache_clear_key 'M-r'

# Audio controls
set -g @powerkit_plugin_audiodevices_input_key 'M-a'
set -g @powerkit_plugin_audiodevices_output_key 'M-s'

# Kubernetes navigation
set -g @powerkit_plugin_kubernetes_context_selector_key 'M-k'
set -g @powerkit_plugin_kubernetes_namespace_selector_key 'M-j'

# Terraform/OpenTofu navigation
set -g @powerkit_plugin_terraform_workspace_key 'M-t'

# Popup sizes
set -g @powerkit_options_width '80%'
set -g @powerkit_options_height '80%'
```
