# Bitwarden Plugin

The Bitwarden plugin provides visual feedback for your Bitwarden vault status and enables quick password and TOTP access directly from tmux through interactive keybindings.

## Features

- **Vault Status**: Shows locked, unlocked, or logged out state
- **Password Selector**: Interactive fuzzy finder to copy passwords
- **TOTP Selector**: Interactive fuzzy finder to copy TOTP codes (Premium feature)
- **Vault Lock Check**: Automatically prompts to unlock when accessing locked vault
- **Session Management**: Automatic BW_SESSION handling in tmux environment
- **Multi-Client Support**: Works with official `bw` CLI and `rbw` (Rust client)
- **Configurable**: Customizable icons, colors, and behavior

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `bw` or `rbw` | At least one | Bitwarden CLI or Bitwarden Rust CLI (either one is sufficient) |
| `fzf` | No | Fuzzy finder for interactive password/TOTP selector (optional) |

## Configuration

### Basic Setup

Add the Bitwarden plugin to your tmux configuration:

```bash
set -g @powerkit_plugins 'bitwarden'
```

### Available Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_bitwarden_icon` | `` | Default icon |
| `@powerkit_plugin_bitwarden_icon_unlocked` | `` | Icon when vault is unlocked |
| `@powerkit_plugin_bitwarden_icon_locked` | `` | Icon when vault is locked |
| `@powerkit_plugin_bitwarden_icon_logged_out` | `` | Icon when logged out |
| `@powerkit_plugin_bitwarden_cache_ttl` | `30` | Cache duration in seconds |
| `@powerkit_plugin_bitwarden_show_when_locked` | `true` | Show plugin when vault is locked |
| `@powerkit_plugin_bitwarden_show_when_unlocked` | `true` | Show plugin when vault is unlocked |
| `@powerkit_plugin_bitwarden_unlocked_accent_color` | `success` | Color when unlocked |
| `@powerkit_plugin_bitwarden_unlocked_accent_color_icon` | `success-subtle` | Icon color when unlocked |
| `@powerkit_plugin_bitwarden_locked_accent_color` | `warning` | Color when locked |
| `@powerkit_plugin_bitwarden_locked_accent_color_icon` | `warning-subtle` | Icon color when locked |
| `@powerkit_plugin_bitwarden_logged_out_accent_color` | `error` | Color when logged out |
| `@powerkit_plugin_bitwarden_logged_out_accent_color_icon` | `error-subtle` | Icon color when logged out |

### Interactive Keybindings

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_bitwarden_password_selector_key` | `C-v` | Keybinding for password selector |
| `@powerkit_plugin_bitwarden_password_selector_width` | `60%` | Popup width |
| `@powerkit_plugin_bitwarden_password_selector_height` | `80%` | Popup height |
| `@powerkit_plugin_bitwarden_unlock_key` | `C-w` | Keybinding to unlock vault |
| `@powerkit_plugin_bitwarden_unlock_width` | `40%` | Unlock popup width |
| `@powerkit_plugin_bitwarden_unlock_height` | `40%` | Unlock popup height |
| `@powerkit_plugin_bitwarden_lock_key` | `` (disabled) | Keybinding to lock vault |
| `@powerkit_plugin_bitwarden_totp_selector_key` | `` (disabled) | Keybinding for TOTP selector (Premium) |
| `@powerkit_plugin_bitwarden_totp_selector_width` | `60%` | TOTP popup width |
| `@powerkit_plugin_bitwarden_totp_selector_height` | `80%` | TOTP popup height |

## Display States

The plugin shows different visual states based on vault status:

| State | Icon | Color | Description |
|-------|------|-------|-------------|
| Unlocked | `` | Success (green) | Vault is accessible |
| Locked | `` | Warning (yellow) | Vault needs unlock |
| Logged Out | `` | Error (red) | Not logged in |

## How It Works

### Vault Detection

The plugin automatically detects the Bitwarden CLI client:

1. **Official CLI (`bw`)**: Full feature support
2. **Rust Client (`rbw`)**: Lightweight alternative with core features

### Session Management

When you unlock the vault via `prefix + Ctrl-w`:

1. Master password is prompted in a secure popup
2. Session key is stored in tmux environment (`BW_SESSION`)
3. All tmux panes can access the unlocked vault
4. Session persists until locked or tmux closes

### Vault Lock Check

When accessing the password or TOTP selector with a locked vault:

1. A prompt appears informing that the vault is locked
2. Press **Enter** to proceed to unlock, or **Esc** to cancel
3. After unlocking, the selector opens automatically
4. No more empty popups when vault is locked

### Password Selection

When you press `prefix + Ctrl-v`:

1. If vault is locked, prompts to unlock first
2. Lists all vault items via fuzzy finder (fzf)
3. Selected password is copied to clipboard
4. Toast notification confirms the action

### TOTP Selection (Premium Feature)

> **Note**: TOTP (Time-based One-Time Password) functionality requires a **Bitwarden Premium** subscription or organization membership.

When you press the configured TOTP key (disabled by default):

1. If vault is locked, prompts to unlock first
2. Lists only items with TOTP configured
3. Selected TOTP code is copied to clipboard
4. Toast notification shows the item name and code

To enable TOTP selector:

```bash
set -g @powerkit_plugin_bitwarden_totp_selector_key 'C-t'
```

## Requirements

### CLI Tools (one required)

**Official Bitwarden CLI:**
```bash
# macOS
brew install bitwarden-cli

# Linux (npm)
npm install -g @bitwarden/cli

# Linux (snap)
sudo snap install bw
```

**Rust Client (alternative):**
```bash
# macOS
brew install rbw

# Linux (cargo)
cargo install rbw
```

### Optional Dependencies

- **fzf**: Required for interactive password/TOTP selection
- **jq**: Faster JSON parsing (optional, falls back to grep/sed)

```bash
# macOS
brew install fzf jq

# Ubuntu/Debian
apt install fzf jq
```

## Performance Optimization

The plugin includes intelligent caching:

- **Cache Duration**: 30 seconds (configurable)
- **Smart Refresh**: Only checks vault status periodically
- **Minimal Commands**: Uses efficient status checks
- **Item Cache**: Password list cached for 10 minutes (reduces API calls)

## Troubleshooting

### Vault Not Detected

1. **Check CLI installation**:
   ```bash
   # Official CLI
   bw status

   # Rust client
   rbw config show
   ```

2. **Verify login status**:
   ```bash
   # Official CLI
   bw login

   # Rust client
   rbw register
   ```

### Session Issues

If vault shows as locked after unlocking:

1. **Use built-in unlock** (`prefix + Ctrl-w`) - handles session automatically
2. **Manual session export**:
   ```bash
   # After unlocking externally
   tmux setenv BW_SESSION "$BW_SESSION"
   ```

### Password Selector Not Working

1. **Ensure fzf is installed**: `which fzf`
2. **Verify vault is unlocked**: Check status indicator
3. **Test CLI directly**:
   ```bash
   bw list items --search test
   ```

### TOTP Not Working

1. **Verify Premium subscription**: TOTP requires Bitwarden Premium
2. **Enable the keybinding**:
   ```bash
   set -g @powerkit_plugin_bitwarden_totp_selector_key 'C-t'
   ```
3. **Test CLI directly**:
   ```bash
   bw get totp <item-id>
   ```

### Plugin Not Showing

1. **Add to plugins list**: Include `bitwarden` in `@powerkit_plugins`
2. **Reload configuration**: `tmux source-file ~/.tmux.conf`
3. **Check visibility settings**:
   ```bash
   # Show when locked (reminder)
   set -g @powerkit_plugin_bitwarden_show_when_locked 'true'
   ```

## Security Considerations

- Master password is never logged or cached
- Session key is stored only in tmux environment
- Plugin uses read-only status checks
- Password/TOTP copying uses secure clipboard
- Vault status check before any sensitive operation

## Compatibility

### Operating Systems

- **Linux**: Full support
- **macOS**: Full support
- **WSL**: Full support

### Client Comparison

| Feature | bw (Official) | rbw (Rust) |
|---------|---------------|------------|
| Speed | Slower startup | Faster |
| Memory | Higher | Lower |
| Session | Manual | Auto-managed |
| Features | Full API | Core features |
| TOTP | Yes (Premium) | Yes (Premium) |

## Examples

### Basic Configuration

```bash
# Enable Bitwarden plugin
set -g @powerkit_plugins 'bitwarden'
```

### Show Only When Locked (Reminder)

```bash
set -g @powerkit_plugins 'bitwarden'
set -g @powerkit_plugin_bitwarden_show_when_locked 'true'
set -g @powerkit_plugin_bitwarden_show_when_unlocked 'false'
```

### Custom Keybindings

```bash
set -g @powerkit_plugins 'bitwarden'
set -g @powerkit_plugin_bitwarden_password_selector_key 'C-p'
set -g @powerkit_plugin_bitwarden_unlock_key 'C-u'
```

### Enable TOTP Selector (Premium)

```bash
set -g @powerkit_plugins 'bitwarden'
set -g @powerkit_plugin_bitwarden_totp_selector_key 'C-t'
```

### Enable Lock Keybinding

```bash
set -g @powerkit_plugins 'bitwarden'
set -g @powerkit_plugin_bitwarden_lock_key 'C-l'
```

### Full Featured Setup

```bash
set -g @powerkit_plugins 'bitwarden'
# Status visibility
set -g @powerkit_plugin_bitwarden_show_when_locked 'true'
set -g @powerkit_plugin_bitwarden_show_when_unlocked 'true'
# Keybindings
set -g @powerkit_plugin_bitwarden_password_selector_key 'C-v'
set -g @powerkit_plugin_bitwarden_unlock_key 'C-w'
set -g @powerkit_plugin_bitwarden_lock_key 'C-l'
set -g @powerkit_plugin_bitwarden_totp_selector_key 'C-t'  # Requires Premium
# Cache
set -g @powerkit_plugin_bitwarden_cache_ttl '60'
```

### Security-Focused Setup

```bash
# Combined with other security plugins
set -g @powerkit_plugins 'smartkey,bitwarden,vpn'
set -g @powerkit_plugin_bitwarden_show_when_locked 'true'
set -g @powerkit_plugin_bitwarden_show_when_unlocked 'false'
```
