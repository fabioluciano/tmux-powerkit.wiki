# Interactive Keybindings

PowerKit includes several interactive features accessible via keybindings. All keybindings use the `Ctrl` modifier (`prefix + Ctrl+key`) for cross-platform compatibility (works on macOS, Linux, and WSL).

## Available Keybindings

| Keybinding | Feature | Plugin |
|------------|---------|--------|
| `prefix + Ctrl-e` | Options viewer | Core |
| `prefix + Ctrl-y` | Keybindings viewer | Core |
| `prefix + Ctrl-r` | Theme selector | Core |
| `prefix + Ctrl-d` | Clear all caches | Core |
| `prefix + Ctrl-q` | Audio input selector | audiodevices |
| `prefix + Ctrl-u` | Audio output selector | audiodevices |
| `prefix + Ctrl-g` | Kubernetes context selector | kubernetes |
| `prefix + Ctrl-s` | Kubernetes namespace selector | kubernetes |
| `prefix + Ctrl-f` | Terraform workspace selector | terraform |
| `prefix + Ctrl-v` | Bitwarden password selector | bitwarden |
| `prefix + Ctrl-w` | Bitwarden unlock vault | bitwarden |
| `prefix + Ctrl-x` | Bitwarden lock vault | bitwarden |
| `prefix + Ctrl-p` | Toggle pomodoro timer | pomodoro |
| `prefix + Ctrl-j` | Jira issue selector | jira |

## Core Features

### Options Viewer (`prefix + Ctrl-e`)

Browse all available PowerKit options in a searchable popup:

- Shows all `@powerkit_*` options
- Displays current values and defaults
- Filterable with fzf

**Configuration:**
```bash
set -g @powerkit_options_key 'C-e'
set -g @powerkit_options_width '80%'
set -g @powerkit_options_height '80%'
```

### Keybindings Viewer (`prefix + Ctrl-y`)

View all tmux keybindings in a searchable popup:

- Shows prefix and non-prefix bindings
- Filterable with fzf
- Color-coded by category

**Configuration:**
```bash
set -g @powerkit_keybindings_key 'C-y'
set -g @powerkit_keybindings_width '80%'
set -g @powerkit_keybindings_height '80%'
```

### Theme Selector (`prefix + Ctrl-r`)

Interactively switch between themes:

- Lists all available themes and variants
- Preview colors before applying
- Instant theme switching

**Configuration:**
```bash
set -g @powerkit_theme_selector_key 'C-r'
```

### Cache Cleaner (`prefix + Ctrl-d`)

Instantly clear all plugin caches for a fresh status update:

- Removes all cached data
- Forces immediate refresh
- Useful after system changes

**Configuration:**
```bash
set -g @powerkit_plugin_cache_clear_key 'C-d'
```

## Audio Device Selection

### Input Device Selector (`prefix + Ctrl-q`)

Select audio input device (microphone):

- Lists all available input devices
- Shows current selection (marked with bullet)
- Instant switch on selection

**Requirements:**
- Linux: `pactl` (PulseAudio/PipeWire)
- macOS: `SwitchAudioSource`

**Configuration:**
```bash
set -g @powerkit_plugin_audiodevices_input_key 'C-q'
```

### Output Device Selector (`prefix + Ctrl-u`)

Select audio output device (speakers/headphones):

- Lists all available output devices
- Shows current selection (marked with bullet)
- Instant switch on selection

**Configuration:**
```bash
set -g @powerkit_plugin_audiodevices_output_key 'C-u'
```

**Note:** Audio keybindings work even when `@powerkit_plugin_audiodevices_show 'off'`.

## Kubernetes Navigation

### Context Selector (`prefix + Ctrl-g`)

Switch Kubernetes contexts:

- Lists all available contexts from kubeconfig
- Shows current context
- Instant switch on selection
- Works even if current cluster is down

**Requirements:**
- `kubectl` installed and available in PATH
- Valid kubeconfig exists (at `$KUBECONFIG` or `~/.kube/config`)
- At least one context configured in kubeconfig

**Note:** Keybindings are only set up when all prerequisites are met. If `kubectl` is not installed or no contexts are configured, the keybindings will not be registered.

**Configuration:**
```bash
set -g @powerkit_plugin_kubernetes_context_selector_key 'C-g'
set -g @powerkit_plugin_kubernetes_context_selector_width '50%'
set -g @powerkit_plugin_kubernetes_context_selector_height '50%'
```

### Namespace Selector (`prefix + Ctrl-s`)

Switch Kubernetes namespaces:

- Lists namespaces in current context
- Shows current namespace
- Requires cluster connectivity
- Shows error via toast if cluster is unreachable

**Configuration:**
```bash
set -g @powerkit_plugin_kubernetes_namespace_selector_key 'C-s'
set -g @powerkit_plugin_kubernetes_namespace_selector_width '50%'
set -g @powerkit_plugin_kubernetes_namespace_selector_height '50%'
```

## Terraform/OpenTofu Navigation

### Workspace Selector (`prefix + Ctrl-f`)

Switch Terraform/OpenTofu workspaces:

- Lists all available workspaces in current directory
- Shows current workspace (marked with bullet)
- Option to create new workspace
- Automatically clears cache after switching
- Refreshes status bar immediately

**Requirements:**
- `terraform` or `tofu` (OpenTofu) installed and available in PATH

**Note:** The keybinding is only set up when either tool is installed. If neither is available, the keybinding will not be registered, even if configured.

**Configuration:**
```bash
set -g @powerkit_plugin_terraform_workspace_key 'C-f'
```

**Note:** Only works when inside a Terraform/OpenTofu project directory.

## Bitwarden Integration

### Password Selector (`prefix + Ctrl-v`)

Select and copy passwords from your Bitwarden vault:

- Lists all vault items with fuzzy search
- Copies password to tmux paste buffer
- Requires unlocked vault

**Requirements:**
- `bw` (official CLI) or `rbw` (Rust client)
- `fzf` for interactive selection
- Unlocked Bitwarden vault

**Configuration:**
```bash
set -g @powerkit_plugin_bitwarden_password_selector_key 'C-v'
set -g @powerkit_plugin_bitwarden_password_selector_width '60%'
set -g @powerkit_plugin_bitwarden_password_selector_height '80%'
```

### Unlock Vault (`prefix + Ctrl-w`)

Unlock your Bitwarden vault:

- Prompts for master password
- Stores session in tmux environment
- All tmux panes can access unlocked vault

**Configuration:**
```bash
set -g @powerkit_plugin_bitwarden_unlock_key 'C-w'
set -g @powerkit_plugin_bitwarden_unlock_width '40%'
set -g @powerkit_plugin_bitwarden_unlock_height '40%'
```

### Lock Vault (`prefix + Ctrl-x`)

Lock your Bitwarden vault immediately:

- Clears the session key
- Vault becomes inaccessible until unlocked

**Configuration:**
```bash
set -g @powerkit_plugin_bitwarden_lock_key 'C-x'
```

See [Bitwarden](Bitwarden) for complete documentation.

## Pomodoro Timer

### Toggle Timer (`prefix + Ctrl-p`)

Toggle the Pomodoro timer on/off:

- Starts work session if timer is idle
- Stops timer if currently running
- Automatically cycles through work/break phases

**Configuration:**
```bash
set -g @powerkit_plugin_pomodoro_toggle_key 'C-p'
```

See [Pomodoro](Pomodoro) for complete documentation.

## Jira Issue Selector

### Issue Selector (`prefix + Ctrl-j`)

Browse and open your assigned Jira issues:

- Lists all issues assigned to you
- Grouped by status (Blocked → In Progress → Backlog)
- Color-coded by status category
- Opens selected issue in browser

**Requirements:**
- `curl` and `jq` installed
- `fzf` for interactive selection
- Jira URL, email, and API token configured

**Configuration:**
```bash
set -g @powerkit_plugin_jira_selector_key 'C-j'
set -g @powerkit_plugin_jira_selector_width '80%'
set -g @powerkit_plugin_jira_selector_height '80%'
```

See [Jira](Jira) for complete documentation.

## Customizing Keybindings

### Changing Keys

To change any keybinding, set the corresponding option:

```bash
# Change options viewer to 'h' instead of 'Ctrl-e'
set -g @powerkit_options_key 'h'

# Change kubernetes context to 'C-k' (Ctrl+k)
set -g @powerkit_plugin_kubernetes_context_selector_key 'C-k'
```

### Key Notation

| Notation | Meaning | Example |
|----------|---------|---------|
| `C-x` | Ctrl + x | `C-k` = Ctrl+k |
| `M-x` | Alt + x | `M-k` = Alt+k |
| `S-x` | Shift + x | `S-k` = Shift+k |
| `x` | Just x | `k` = k |

**Note:** `Ctrl` keybindings (`C-x`) are recommended for cross-platform compatibility. `Alt` keybindings (`M-x`) may not work on macOS without terminal configuration.

### Disabling Keybindings

Set the key to empty string to disable:

```bash
# Disable options viewer keybinding
set -g @powerkit_options_key ''

# Disable kubernetes selectors
set -g @powerkit_plugin_kubernetes_context_selector_key ''
set -g @powerkit_plugin_kubernetes_namespace_selector_key ''

# Disable bitwarden keybindings
set -g @powerkit_plugin_bitwarden_password_selector_key ''
set -g @powerkit_plugin_bitwarden_unlock_key ''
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
| Theme selector | `fzf` | `fzf` |
| Audio device selector | `pactl`, `fzf` | `SwitchAudioSource`, `fzf` |
| Kubernetes selectors | `kubectl`, `fzf` | `kubectl`, `fzf` |
| Terraform workspace selector | `terraform` or `tofu` | `terraform` or `tofu` |
| Bitwarden features | `bw` or `rbw`, `fzf` | `bw` or `rbw`, `fzf` |
| Pomodoro timer | - | - |
| Jira issue selector | `curl`, `jq`, `fzf` | `curl`, `jq`, `fzf` |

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
4. Use `prefix + Ctrl-y` to see all current bindings

### Audio Selector Not Working

1. Check if required tool is installed (`pactl` or `SwitchAudioSource`)
2. Verify audio service is running
3. Check `prefix + Ctrl-e` to see current key binding

### Kubernetes Selector Shows Error

1. Ensure `kubectl` is installed
2. Check kubeconfig is valid: `kubectl config get-contexts`
3. For namespace selector, verify cluster is reachable

### Bitwarden Not Working

1. Ensure `bw` or `rbw` is installed and in PATH
2. Check if logged in: `bw status` or `rbw config show`
3. Unlock vault first: `prefix + Ctrl-w`
4. Verify fzf is installed for interactive selection

### Keybinding Conflicts

If a keybinding doesn't work, it may conflict with tmux defaults or other plugins:

1. Check conflicts: `tmux list-keys | grep <key>`
2. Change the PowerKit keybinding to a different key
3. Or unbind the conflicting key: `unbind <key>`

## Example Configuration

```bash
# Core keybindings
set -g @powerkit_options_key 'C-e'
set -g @powerkit_keybindings_key 'C-y'
set -g @powerkit_theme_selector_key 'C-r'
set -g @powerkit_plugin_cache_clear_key 'C-d'

# Audio controls
set -g @powerkit_plugin_audiodevices_input_key 'C-q'
set -g @powerkit_plugin_audiodevices_output_key 'C-u'

# Kubernetes navigation
set -g @powerkit_plugin_kubernetes_context_selector_key 'C-g'
set -g @powerkit_plugin_kubernetes_namespace_selector_key 'C-s'

# Terraform/OpenTofu navigation
set -g @powerkit_plugin_terraform_workspace_key 'C-f'

# Bitwarden integration
set -g @powerkit_plugin_bitwarden_password_selector_key 'C-v'
set -g @powerkit_plugin_bitwarden_unlock_key 'C-w'
set -g @powerkit_plugin_bitwarden_lock_key 'C-x'

# Pomodoro timer
set -g @powerkit_plugin_pomodoro_toggle_key 'C-p'

# Jira issues
set -g @powerkit_plugin_jira_selector_key 'C-j'

# Popup sizes
set -g @powerkit_options_width '80%'
set -g @powerkit_options_height '80%'
```
