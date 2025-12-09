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
set -g @plugin 'fabioluciano/tmux-powerkit'
```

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
run ~/.tmux/plugins/tmux-powerkit/tmux-powerkit.tmux
```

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

If you encounter issues:
- Make sure tmux version is 2.1 or higher: `tmux -V`
- Verify Nerd Font is installed and configured in your terminal
- Check the [Troubleshooting](Troubleshooting) guide
