# Troubleshooting

Common issues and solutions for PowerKit.

## Installation Issues

### Plugin Not Loading

**Symptoms:** Status bar looks default, no PowerKit styling

**Solutions:**

1. Verify TPM is installed:
   ```bash
   ls ~/.tmux/plugins/tpm
   ```

2. Check plugin is in tmux.conf:
   ```bash
   grep 'powerkit' ~/.tmux.conf
   ```

3. Install/update plugins:
   - Press `prefix + I` to install
   - Press `prefix + U` to update

4. Reload configuration:
   ```bash
   tmux source ~/.tmux.conf
   ```

### Icons Not Displaying

**Symptoms:** Boxes, question marks, or garbled characters instead of icons

**Solutions:**

1. Install a [Nerd Font](https://www.nerdfonts.com/)
2. Configure your terminal to use the Nerd Font
3. Verify font is working:
   ```bash
   echo -e "\ue0b0 \ue0b2 \uf489"  # Should show powerline arrows
   ```

### Colors Wrong

**Symptoms:** Wrong colors, no colors, or colors look washed out

**Solutions:**

1. Enable true color in tmux:
   ```bash
   set -g default-terminal "tmux-256color"
   set -ag terminal-overrides ",xterm-256color:RGB"
   ```

2. Verify terminal supports true color:
   ```bash
   echo $TERM
   # Should be xterm-256color or similar
   ```

3. Check theme is set correctly:
   ```bash
   tmux show-option -gv @powerkit_theme
   tmux show-option -gv @powerkit_theme_variant
   ```

## Theme Issues

### Theme Not Applying

**Symptoms:** Colors from wrong theme or default colors

**Solutions:**

1. Ensure both options are set:
   ```bash
   set -g @powerkit_theme 'tokyo-night'
   set -g @powerkit_theme_variant 'night'
   ```

2. Check theme exists:
   ```bash
   ls ~/.tmux/plugins/tmux-powerkit/src/themes/
   ```

3. Verify variant exists for theme:
   ```bash
   ls ~/.tmux/plugins/tmux-powerkit/src/themes/tokyo-night/
   # Should show: night.sh storm.sh moon.sh day.sh
   ```

### Wrong Color After Migration

**Symptoms:** Using old `@theme_*` options, colors not working

**Solutions:**

1. Update all options from `@theme_*` to `@powerkit_*`
2. Update `@powerkit_theme_variant` to `@powerkit_theme_variant`
3. See [Migration Guide](Migration-Guide) for complete mapping

## Plugin Issues

### Plugin Not Showing

**Symptoms:** Plugin enabled but not visible in status bar

**Solutions:**

1. Check plugin is in list:
   ```bash
   tmux show-option -gv @powerkit_plugins
   ```

2. Verify plugin name is correct (no typos)

3. Check if plugin has show condition:
   ```bash
   # Some plugins hide when inactive
   set -g @powerkit_plugin_camera_show_when_inactive 'true'
   set -g @powerkit_plugin_vpn_show_when_disconnected 'true'
   ```

4. Clear cache and reload:
   - Press `prefix + Q`
   - Reload: `tmux source ~/.tmux.conf`

### Plugin Shows Error or Empty

**Symptoms:** Plugin shows nothing or error text

**Solutions:**

1. Check dependencies are installed:
   - `cpu/memory/disk`: Native (no deps)
   - `git`: `git` command
   - `kubernetes`: `kubectl`
   - `weather`: Internet connection
   - `wifi`: `nmcli` (Linux) or `airport` (macOS)
   - `bluetooth`: `bluetoothctl` (Linux)
   - `audiodevices`: `pactl` (Linux) or `SwitchAudioSource` (macOS)

2. Run plugin manually to see errors:
   ```bash
   bash ~/.tmux/plugins/tmux-powerkit/src/plugin/wifi.sh
   ```

3. Check plugin-specific requirements in wiki documentation

### Stale Plugin Data

**Symptoms:** Plugin shows old data, doesn't update

**Solutions:**

1. Clear cache: `prefix + Q`

2. Reduce cache TTL:
   ```bash
   set -g @powerkit_plugin_<name>_cache_ttl '5'
   ```

3. Check cache files:
   ```bash
   ls -la ~/.cache/tmux-powerkit/
   ```

## Keybinding Issues

### Keybinding Not Working

**Symptoms:** Pressing keybinding does nothing

**Solutions:**

1. Check keybinding is set:
   ```bash
   tmux show-option -gv @powerkit_options_key
   ```

2. Verify no conflict with other bindings:
   ```bash
   tmux list-keys | grep "your-key"
   ```

3. Check tmux version supports feature:
   ```bash
   tmux -V
   # Popups require tmux 3.2+
   ```

4. Verify `fzf` is installed (required for selectors)

### Popup Not Appearing

**Symptoms:** Keybinding works but no popup

**Solutions:**

1. Upgrade tmux to 3.2+:
   ```bash
   tmux -V
   ```

2. Install fzf:
   ```bash
   # macOS
   brew install fzf
   
   # Ubuntu/Debian
   apt install fzf
   ```

3. Check popup dimensions aren't too large:
   ```bash
   set -g @powerkit_options_width '60%'
   set -g @powerkit_options_height '60%'
   ```

## Performance Issues

### Status Bar Slow/Laggy

**Solutions:**

1. Reduce number of plugins
2. Increase status interval:
   ```bash
   set -g @powerkit_status_interval '10'
   ```
3. Increase cache TTLs
4. See [Performance & Caching](Performance-Caching)

### High CPU Usage

**Solutions:**

1. Check which plugins are expensive:
   ```bash
   time ~/.tmux/plugins/tmux-powerkit/src/plugin/<name>.sh
   ```

2. Disable expensive features:
   ```bash
   set -g @powerkit_plugin_kubernetes_display_mode 'connected'
   set -g @powerkit_plugin_bluetooth_show_battery 'false'
   ```

3. Increase cache TTLs

## Platform-Specific Issues

### Linux

**WiFi not working:**
```bash
# Install nmcli
apt install network-manager
```

**Audio not working:**
```bash
# Install PulseAudio tools
apt install pulseaudio-utils
```

**Temperature not working:**
```bash
# Check sensors
apt install lm-sensors
sensors
```

### macOS

**Audio device selector not working:**
```bash
# Install SwitchAudioSource
brew install switchaudio-osx
```

**Microphone plugin not working:**
- macOS has privacy restrictions that prevent reading microphone state
- Plugin is disabled on macOS by design

### WSL

**Many plugins don't work:**
- WSL has limited access to Windows hardware
- Use only supported plugins: datetime, cpu, memory, git, hostname

## Getting Help

### Debug Information

When reporting issues, include:

```bash
# tmux version
tmux -V

# Plugin version
cd ~/.tmux/plugins/tmux-powerkit && git rev-parse HEAD

# Current options
tmux show-options -g | grep powerkit

# OS info
uname -a
```

### Reporting Issues

1. Check existing issues: [GitHub Issues](https://github.com/fabioluciano/tmux-powerkit/issues)
2. Include debug information above
3. Describe steps to reproduce
4. Include relevant tmux.conf configuration

## Quick Fixes

### Reset Everything

```bash
# Clear cache
rm -rf ~/.cache/tmux-powerkit/

# Kill tmux server
tmux kill-server

# Start fresh
tmux
```

### Minimal Config Test

Create a minimal config to isolate issues:

```bash
# ~/.tmux.conf.test
set -g default-terminal "tmux-256color"

set -g @powerkit_theme 'tokyo-night'
set -g @powerkit_theme_variant 'night'
set -g @powerkit_plugins 'datetime'

set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'fabioluciano/tmux-powerkit'
run '~/.tmux/plugins/tpm/tpm'
```

```bash
# Test with minimal config
tmux -f ~/.tmux.conf.test
```
