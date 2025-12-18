# Installation

## Prerequisites

- tmux version 2.1 or higher
- A terminal that supports true color (24-bit)
- A [Nerd Font](https://www.nerdfonts.com/) for icons

## Installation Methods

### Using TPM (Recommended)

[TPM](https://github.com/tmux-plugins/tpm) is the recommended way to install tmux plugins.

1. Add the following to your `~/.tmux.conf`:

```bash
# =============================================================
# IMPORTANT: All @powerkit_* options MUST come BEFORE the plugin
# declaration and TPM run command
# =============================================================

# 1. First: PowerKit configuration
set -g @powerkit_theme 'tokyo-night'
set -g @powerkit_theme_variant 'night'
set -g @powerkit_plugins 'datetime,weather,battery,cpu,memory'
set -g @powerkit_session_icon 'auto'

# 2. Then: Plugin declarations
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'fabioluciano/tmux-powerkit'

# 3. Last: Run TPM (this must be the last line)
run '~/.tmux/plugins/tpm/tpm'
```

> **Note:** Options are loaded once when the plugin initializes. If you add or change options after the `run` command, they will not take effect until you restart tmux or kill the server (`tmux kill-server`).

2. Press `prefix + I` (capital i, as in Install) to fetch and install the plugin.

3. Reload tmux configuration:

```bash
tmux source-file ~/.tmux.conf
```

### Manual Installation

1. Clone the repository:

```bash
git clone https://github.com/fabioluciano/tmux-powerkit.git ~/.tmux/plugins/tmux-powerkit
```

2. Add to your `~/.tmux.conf`:

```bash
# =============================================================
# IMPORTANT: All @powerkit_* options MUST come BEFORE the run command
# =============================================================

# 1. First: PowerKit configuration
set -g @powerkit_theme 'tokyo-night'
set -g @powerkit_theme_variant 'night'
set -g @powerkit_plugins 'datetime,weather,battery,cpu,memory'
set -g @powerkit_session_icon 'auto'

# 2. Last: Run the plugin
run ~/.tmux/plugins/tmux-powerkit/tmux-powerkit.tmux
```

> **Note:** Options are loaded once when the plugin initializes. If you add or change options after the `run` command, they will not take effect until you restart tmux or kill the server (`tmux kill-server`).

3. Reload tmux configuration:

```bash
tmux source-file ~/.tmux.conf
```

## Terminal Configuration

For best results, ensure your terminal supports true color:

```bash
set -g default-terminal "tmux-256color"
set -ag terminal-overrides ",xterm-256color:RGB"
```

## Verifying Installation

After installation, you should see the PowerKit theme applied to your tmux status bar. The default configuration shows:
- Session name with OS icon (left)
- Date/time and system info (right)

## Migrating from tmux-tokyo-night

If you're upgrading from the old `tmux-tokyo-night` plugin:

1. Update the plugin reference:
```bash
# Old
set -g @plugin 'fabioluciano/tmux-tokyo-night'

# New
set -g @plugin 'fabioluciano/tmux-powerkit'
```

2. Update option prefixes from `@theme_*` to `@powerkit_*`

3. See the complete [Migration Guide](Migration-Guide) for details.

## Next Steps

- [Quick Start Guide](Quick-Start) - Basic configuration
- [Theme Variations](Theme-Variations) - Choose your color scheme
- [Plugin System](Plugin-System-Overview) - Enable more plugins

## Troubleshooting

### Options not taking effect

If your `@powerkit_*` options are not working:

1. **Check the order in your tmux.conf**: All options must be defined BEFORE the `run` command (see examples above)

2. **Restart tmux completely**: Options are cached at startup. After changing options:
   ```bash
   # Option 1: Kill the tmux server and restart
   tmux kill-server
   tmux

   # Option 2: Clear cache and reload
   # Press: prefix + Ctrl-d (clears plugin caches)
   # Then: tmux source-file ~/.tmux.conf
   ```

3. **Verify your option syntax**: Options use the format `@powerkit_*`, not `@theme_*`

### Icons not displaying correctly

If separators or icons appear as boxes or question marks:

1. **Install a Nerd Font**: Download from [nerdfonts.com](https://www.nerdfonts.com/)
2. **Configure your terminal** to use the Nerd Font
3. **Verify the font**: Run `echo -e "\ue0b0 \ue0b2 \uf303"` - you should see powerline arrows and an Arch Linux icon

### Other issues

- Make sure tmux version is 2.1 or higher: `tmux -V`
- Verify Nerd Font is installed and configured in your terminal
- Check the [Troubleshooting](Troubleshooting) guide for more solutions
