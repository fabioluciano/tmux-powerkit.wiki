# Installation

## Requirements

- **tmux** 3.0+ (recommended: 3.2+)
- **Bash** 4.0+ (macOS users: `brew install bash`)
- **Nerd Font** for icons (recommended: [JetBrainsMono Nerd Font](https://www.nerdfonts.com/))

## TPM Installation (Recommended)

Add to your `~/.tmux.conf`:

```bash
set -g @plugin 'fabioluciano/tmux-powerkit'
```

Install with `prefix + I` (capital i).

## Manual Installation

### Shallow Clone (Recommended)

For faster download (~1.5 MB instead of ~20 MB):

```bash
git clone --depth 1 https://github.com/fabioluciano/tmux-powerkit.git ~/.tmux/plugins/tmux-powerkit
```

### Full Clone

If you need the full git history:

```bash
git clone https://github.com/fabioluciano/tmux-powerkit.git ~/.tmux/plugins/tmux-powerkit
```

### Tarball Download (No Git Required)

Download without git (smallest size):

```bash
mkdir -p ~/.tmux/plugins
curl -L https://github.com/fabioluciano/tmux-powerkit/archive/refs/heads/main.tar.gz | tar xz -C ~/.tmux/plugins
mv ~/.tmux/plugins/tmux-powerkit-main ~/.tmux/plugins/tmux-powerkit
```

### Configuration

Add to your `~/.tmux.conf`:

```bash
run-shell ~/.tmux/plugins/tmux-powerkit/tmux-powerkit.tmux
```

Reload tmux:

```bash
tmux source ~/.tmux.conf
```

## Verify Installation

After installation, you should see the PowerKit status bar. Press `prefix + C-e` to open the options viewer and verify the configuration.

## Nerd Font Setup

PowerKit uses Nerd Font icons. Install a Nerd Font and configure your terminal:

### macOS

```bash
brew tap homebrew/cask-fonts
brew install --cask font-jetbrains-mono-nerd-font
```

### Linux

Download from [Nerd Fonts](https://www.nerdfonts.com/font-downloads) and install to `~/.local/share/fonts`.

### Terminal Configuration

Configure your terminal to use the Nerd Font:
- **iTerm2**: Preferences → Profiles → Text → Font
- **Alacritty**: `font.normal.family` in config
- **Kitty**: `font_family` in config

## Bash 4+ on macOS

macOS ships with Bash 3. Install Bash 4+:

```bash
brew install bash
```

PowerKit will automatically detect and use the newer version.

## Next Steps

- [Quick Start](Quick-Start) - Basic configuration
- [Configuration](Configuration) - All options
- [Themes](Themes) - Available themes
