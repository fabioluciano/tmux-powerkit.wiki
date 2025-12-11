# Interactive Keybindings

PowerKit includes several interactive features accessible via keybindings.

## Available Keybindings

| Keybinding | Feature | Plugin |
|------------|---------|--------|
| `prefix + ?` | Options viewer | Core |
| `prefix + B` | Keybindings viewer | Core |
| `prefix + Q` | Clear all caches | Core |
| `prefix + J` | Audio input selector | audiodevices |
| `prefix + O` | Audio output selector | audiodevices |
| `prefix + m` | Microphone mute toggle | microphone |
| `prefix + K` | Kubernetes context selector | kubernetes |
| `prefix + N` | Kubernetes namespace selector | kubernetes |
| `prefix + W` | Terraform workspace selector | terraform |

## Core Features

### Options Viewer (`prefix + ?`)

Browse all available PowerKit options in a searchable popup:

- Shows all `@powerkit_*` options
- Displays current values
- Filterable with fzf

**Configuration:**
```bash
set -g @powerkit_options_key '?'
set -g @powerkit_options_width '80%'
set -g @powerkit_options_height '80%'
```

### Keybindings Viewer (`prefix + B`)

View all tmux keybindings in a searchable popup:

- Shows prefix and non-prefix bindings
- Filterable with fzf
- Color-coded by category

**Configuration:**
```bash
set -g @powerkit_keybindings_key 'B'
set -g @powerkit_keybindings_width '80%'
set -g @powerkit_keybindings_height '80%'
```

### Cache Cleaner (`prefix + Q`)

Instantly clear all plugin caches for a fresh status update:

- Removes all cached data
- Forces immediate refresh
- Useful after system changes

**Configuration:**
```bash
set -g @powerkit_plugin_cache_clear_key 'Q'
```

## Audio Device Selection

### Input Device Selector (`prefix + J`)

Select audio input device (microphone):

- Lists all available input devices
- Shows current selection
- Instant switch on selection

**Requirements:**
- Linux: `pactl` (PulseAudio)
- macOS: `SwitchAudioSource`

**Configuration:**
```bash
set -g @powerkit_plugin_audiodevices_input_key 'J'
```

### Output Device Selector (`prefix + O`)

Select audio output device (speakers/headphones):

- Lists all available output devices
- Shows current selection
- Instant switch on selection

**Configuration:**
```bash
set -g @powerkit_plugin_audiodevices_output_key 'O'
```

**Note:** Audio keybindings work even when `@powerkit_plugin_audiodevices_show 'off'`.

## Microphone Control

### Mute Toggle (`prefix + m`)

Toggle microphone mute state:

- Mutes/unmutes default input device
- Visual feedback in status bar (if microphone plugin enabled)
- Works system-wide

**Requirements:**
- Linux: `pactl` (PulseAudio)

**Configuration:**
```bash
set -g @powerkit_plugin_microphone_mute_key 'm'
```

## Kubernetes Navigation

### Context Selector (`prefix + K`)

Switch Kubernetes contexts:

- Lists all available contexts from kubeconfig
- Shows current context
- Instant switch on selection

**Requirements:**
- `kubectl` installed
- Valid kubeconfig

**Configuration:**
```bash
set -g @powerkit_plugin_kubernetes_context_selector_key 'K'
set -g @powerkit_plugin_kubernetes_context_selector_width '50%'
set -g @powerkit_plugin_kubernetes_context_selector_height '50%'
```

### Namespace Selector (`prefix + N`)

Switch Kubernetes namespaces:

- Lists namespaces in current context
- Shows current namespace
- Requires cluster connectivity

**Note:** Shows error message if cluster is unreachable.

**Configuration:**
```bash
set -g @powerkit_plugin_kubernetes_namespace_selector_key 'N'
set -g @powerkit_plugin_kubernetes_namespace_selector_width '50%'
set -g @powerkit_plugin_kubernetes_namespace_selector_height '50%'
```

## Terraform/OpenTofu Navigation

### Workspace Selector (`prefix + W`)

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
set -g @powerkit_plugin_terraform_workspace_key 'W'
```

**Note:** Only works when inside a Terraform/OpenTofu project directory.

## Customizing Keybindings

### Changing Keys

To change any keybinding, set the corresponding option:

```bash
# Change options viewer to 'h' instead of '?'
set -g @powerkit_options_key 'h'

# Change kubernetes context to 'C-k' (Ctrl+k)
set -g @powerkit_plugin_kubernetes_context_selector_key 'C-k'
```

### Disabling Keybindings

Set the key to empty string to disable:

```bash
# Disable options viewer keybinding
set -g @powerkit_options_key ''

# Disable microphone mute toggle
set -g @powerkit_plugin_microphone_mute_key ''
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
| Microphone mute | `pactl` | N/A |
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

### Audio Selector Not Working

1. Check if required tool is installed (`pactl` or `SwitchAudioSource`)
2. Verify audio service is running
3. Check `prefix + ?` to see current key binding

### Kubernetes Selector Shows Error

1. Ensure `kubectl` is installed
2. Check kubeconfig is valid: `kubectl config get-contexts`
3. For namespace selector, verify cluster is reachable

## Example Configuration

```bash
# Core keybindings
set -g @powerkit_options_key '?'
set -g @powerkit_keybindings_key 'B'
set -g @powerkit_plugin_cache_clear_key 'Q'

# Audio controls
set -g @powerkit_plugin_audiodevices_input_key 'J'
set -g @powerkit_plugin_audiodevices_output_key 'O'
set -g @powerkit_plugin_microphone_mute_key 'm'

# Kubernetes navigation
set -g @powerkit_plugin_kubernetes_context_selector_key 'K'
set -g @powerkit_plugin_kubernetes_namespace_selector_key 'N'

# Terraform/OpenTofu navigation
set -g @powerkit_plugin_terraform_workspace_key 'W'

# Popup sizes
set -g @powerkit_options_width '80%'
set -g @powerkit_options_height '80%'
```
