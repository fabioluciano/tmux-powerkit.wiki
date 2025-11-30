# Troubleshooting

Common issues and solutions for Tokyo Night theme.

## Installation Issues

### Theme not loading

**Symptoms**: Tmux looks default, no Tokyo Night colors

**Solutions**:

1. **Verify TPM installation**:
   ```bash
   ls ~/.tmux/plugins/tpm
   ```
   If missing, install TPM first (see [Installation](Installation)).

2. **Check tmux.conf syntax**:
   ```bash
   # Ensure this is in ~/.tmux.conf
   set -g @plugin 'fabioluciano/tmux-tokyo-night'
   
   # TPM must be at the end
   run '~/.tmux/plugins/tpm/tpm'
   ```

3. **Install plugins**:
   Press `prefix + I` (capital i) to install plugins

4. **Reload tmux**:
   ```bash
   tmux source ~/.tmux.conf
   ```

5. **Check installation**:
   ```bash
   ls ~/.tmux/plugins/tmux-tokyo-night
   ```

### TPM error messages

**Error**: `/opt/homebrew/opt/tpm/share/tpm/tpm returned 1`

**Solution**: This is usually due to incorrect configuration. Ensure:

```bash
# In ~/.tmux.conf, use the correct TPM path
run '~/.tmux/plugins/tpm/tpm'

# NOT these:
# run '/opt/homebrew/opt/tpm/share/tpm/tpm'  # Wrong
# run '/usr/share/tmux-plugin-manager/tpm'  # Wrong
```

**Error**: `Plugin 'fabioluciano/tmux-tokyo-night' not found`

**Solution**:
```bash
# Check ~/.tmux.conf has correct plugin name
set -g @plugin 'fabioluciano/tmux-tokyo-night'

# Press prefix + I to install
# Check for errors in tmux command prompt
```

## Display Issues

### Colors look wrong

**Symptoms**: Colors don't match Tokyo Night palette

**Solutions**:

1. **Check terminal color support**:
   ```bash
   echo $TERM
   # Should be: tmux-256color or screen-256color
   ```

2. **Set correct TERM in tmux.conf**:
   ```bash
   set -g default-terminal "tmux-256color"
   set -ga terminal-overrides ",*256col*:Tc"
   ```

3. **Verify terminal emulator** supports 256 colors:
   - iTerm2: ✅ Full support
   - Alacritty: ✅ Full support
   - Kitty: ✅ Full support
   - Terminal.app: ⚠️ Limited (use iTerm2 instead)
   - Windows Terminal: ✅ Full support

4. **Test colors**:
   ```bash
   # Run color test
   for i in {0..255}; do
     printf "\x1b[48;5;%sm%3d\e[0m " "$i" "$i"
     if (( i == 15 )) || (( i > 15 )) && (( (i-15) % 6 == 0 )); then
       printf "\n";
     fi
   done
   ```

### Powerline separators not showing

**Symptoms**: Seeing �, , or boxes instead of  

**Solutions**:

1. **Install a Nerd Font**:
   ```bash
   # macOS
   brew tap homebrew/cask-fonts
   brew install --cask font-hack-nerd-font
   brew install --cask font-fira-code-nerd-font
   brew install --cask font-jetbrains-mono-nerd-font
   ```

2. **Configure terminal to use Nerd Font**:
   - iTerm2: Preferences → Profiles → Text → Font
   - Alacritty: Edit `~/.config/alacritty/alacritty.yml`:
     ```yaml
     font:
       normal:
         family: "Hack Nerd Font"
     ```

3. **Alternative**: Use simple separators:
   ```bash
   set -g @theme_left_separator '|'
   set -g @theme_right_separator '|'
   ```

### Icons not displaying

**Symptoms**: Seeing boxes or question marks instead of icons

**Solution**: Same as Powerline separators - install a Nerd Font.

**Verify Nerd Font**:
```bash
echo "    "
# Should show actual icons, not boxes
```

## Plugin Issues

### Plugin not showing

**Symptoms**: Plugin enabled but not visible in status bar

**Troubleshooting steps**:

1. **Verify plugin is enabled**:
   ```bash
   tmux show-options -g | grep @theme_plugins
   ```

2. **Check plugin name spelling**:
   ```bash
   # Correct
   set -g @theme_plugins 'datetime,battery,cpu'
   
   # Wrong - typo in plugin name
   set -g @theme_plugins 'datetime,batery,cpu'
   ```

3. **Test plugin directly**:
   ```bash
   ~/.tmux/plugins/tmux-tokyo-night/src/plugin/battery.sh
   # Should output battery info
   ```

4. **Check conditional plugins**:
   Some plugins hide automatically:
   - **Battery**: Hidden on desktop (no battery)
   - **WiFi**: Hidden when disconnected
   - **VPN**: Hidden when not connected
   - **Bluetooth**: Hidden when off
   - **Git**: Hidden outside Git repos

5. **Clear cache**:
   ```bash
   rm -rf /tmp/tmux-tokyo-night-cache/
   tmux source ~/.tmux.conf
   ```

6. **Check dependencies**:
   ```bash
   # Example for Git plugin
   which git
   
   # Example for Docker plugin
   docker ps
   ```

### Plugin showing incorrect data

**Symptoms**: Plugin displays but shows wrong/stale information

**Solutions**:

1. **Reduce cache TTL**:
   ```bash
   set -g @theme_plugin_cpu_cache_ttl 1
   ```

2. **Clear cache**:
   ```bash
   rm -rf /tmp/tmux-tokyo-night-cache/
   ```

3. **Test plugin output**:
   ```bash
   # Test directly
   ~/.tmux/plugins/tmux-tokyo-night/src/plugin/cpu.sh
   
   # Clear cache and test again
   rm /tmp/tmux-tokyo-night-cache/cpu.cache
   ~/.tmux/plugins/tmux-tokyo-night/src/plugin/cpu.sh
   ```

4. **Check system command**:
   ```bash
   # For CPU plugin
   ps -A -o %cpu | awk '{s+=$1} END {print s}'
   
   # For Memory plugin
   cat /proc/meminfo  # Linux
   vm_stat  # macOS
   ```

### Weather plugin not working

**Specific troubleshooting**:

1. **Check internet connection**:
   ```bash
   curl wttr.in/London?format=3
   ```

2. **Verify location**:
   ```bash
   tmux show-options -g | grep weather_location
   ```

3. **Test API directly**:
   ```bash
   location="New York"
   curl "wttr.in/${location}?format=3"
   ```

4. **Check firewall**: Some networks block wttr.in

## Performance Issues

### High CPU usage

**Symptoms**: tmux consuming significant CPU

**Solutions**:

1. **Identify expensive plugins**:
   ```bash
   # Time each plugin
   time ~/.tmux/plugins/tmux-tokyo-night/src/plugin/cpu.sh
   time ~/.tmux/plugins/tmux-tokyo-night/src/plugin/weather.sh
   time ~/.tmux/plugins/tmux-tokyo-night/src/plugin/homebrew.sh
   ```

2. **Increase cache TTL**:
   ```bash
   # Increase TTL for all plugins
   set -g @theme_plugin_cpu_cache_ttl 5
   set -g @theme_plugin_memory_cache_ttl 5
   set -g @theme_plugin_network_cache_ttl 5
   ```

3. **Reduce status-interval**:
   ```bash
   # Default is 2 seconds, increase to 5
   set -g status-interval 5
   ```

4. **Disable unused plugins**:
   ```bash
   # Only enable what you need
   set -g @theme_plugins 'datetime,battery,cpu'
   ```

5. **Check for zombie processes**:
   ```bash
   ps aux | grep tmux
   killall -9 tmux  # Nuclear option - closes all sessions
   ```

### Slow startup

**Symptoms**: tmux takes long to start or reload

**Solutions**:

1. **Disable expensive plugins during startup**:
   Weather and package manager plugins are slow on first run

2. **Check plugin dependencies**:
   Ensure all required commands are installed

3. **Profile startup**:
   ```bash
   time tmux source ~/.tmux.conf
   ```

## Configuration Issues

### Changes not applying

**Symptoms**: Modified tmux.conf but nothing changed

**Solutions**:

1. **Reload configuration**:
   ```bash
   tmux source ~/.tmux.conf
   ```
   Or press: `prefix + :` then type `source ~/.tmux.conf`

2. **Check for syntax errors**:
   ```bash
   tmux source ~/.tmux.conf
   # Look for error messages
   ```

3. **Verify file location**:
   ```bash
   # Should exist
   ls -la ~/.tmux.conf
   
   # Make sure you're editing the right file
   echo $HOME/.tmux.conf
   ```

4. **Kill and restart tmux**:
   ```bash
   tmux kill-server
   tmux
   ```

### Color customization not working

**Symptoms**: Set custom colors but seeing defaults

**Solution**: Ensure you're setting colors BEFORE loading the plugin:

```bash
# CORRECT order:
set -g @theme_variation 'night'
set -g @theme_plugin_cpu_accent_color 'red'
set -g @plugin 'fabioluciano/tmux-tokyo-night'
run '~/.tmux/plugins/tpm/tpm'

# WRONG order:
set -g @plugin 'fabioluciano/tmux-tokyo-night'
run '~/.tmux/plugins/tpm/tpm'
set -g @theme_plugin_cpu_accent_color 'red'  # Too late!
```

## Interactive Features Issues

### Keybindings not working

**Symptoms**: `prefix + ?` or `prefix + K` doesn't work

**Solutions**:

1. **Check scripts exist**:
   ```bash
   ls ~/.tmux/plugins/tmux-tokyo-night/src/helpers/
   ```

2. **Verify permissions**:
   ```bash
   chmod +x ~/.tmux/plugins/tmux-tokyo-night/src/helpers/*.sh
   ```

3. **Test directly**:
   ```bash
   ~/.tmux/plugins/tmux-tokyo-night/src/helpers/options_viewer.sh
   ```

4. **Check for conflicts**:
   ```bash
   tmux list-keys | grep ?
   ```

### Kubernetes selectors not working

**Requirements**:
- Kubernetes plugin enabled
- kubectl installed and configured
- Valid kubeconfig at ~/.kube/config

**Solutions**:

1. **Verify kubectl**:
   ```bash
   which kubectl
   kubectl config view
   ```

2. **Test commands**:
   ```bash
   kubectl config get-contexts
   kubectl get namespaces
   ```

## Getting Help

### Debugging Steps

1. **Enable tmux verbose mode**:
   ```bash
   tmux -v
   ```

2. **Check tmux version**:
   ```bash
   tmux -V
   # Recommended: 3.0+
   ```

3. **Verify plugin installation**:
   ```bash
   ls -la ~/.tmux/plugins/tmux-tokyo-night/
   ```

4. **Check logs**:
   ```bash
   # Check for errors
   tmux show-messages
   ```

5. **Test with minimal config**:
   Create `~/.tmux-test.conf`:
   ```bash
   set -g @plugin 'tmux-plugins/tpm'
   set -g @plugin 'fabioluciano/tmux-tokyo-night'
   set -g @theme_plugins 'datetime'
   run '~/.tmux/plugins/tpm/tpm'
   ```
   
   Test:
   ```bash
   tmux -f ~/.tmux-test.conf
   ```

### Reporting Issues

When reporting bugs, include:

1. **tmux version**: `tmux -V`
2. **OS and version**: `uname -a`
3. **Terminal emulator**: (iTerm2, Alacritty, etc.)
4. **Your tmux.conf**: Relevant sections
5. **Error messages**: Exact output
6. **Steps to reproduce**: What you did
7. **Expected vs actual**: What should happen vs what happens

**GitHub Issues**: https://github.com/fabioluciano/tmux-tokyo-night/issues

## Common Mistakes

### ❌ TPM not at the end
```bash
run '~/.tmux/plugins/tpm/tpm'
set -g @plugin 'fabioluciano/tmux-tokyo-night'  # Too late!
```

### ✅ Correct order
```bash
set -g @plugin 'fabioluciano/tmux-tokyo-night'
run '~/.tmux/plugins/tpm/tpm'  # Always last
```

### ❌ Typo in plugin name
```bash
set -g @theme_plugins 'datetime,batery'  # "batery" typo
```

### ✅ Correct spelling
```bash
set -g @theme_plugins 'datetime,battery'
```

### ❌ Wrong quote style
```bash
set -g @theme_plugins "datetime,battery"  # Works but not recommended
```

### ✅ Single quotes
```bash
set -g @theme_plugins 'datetime,battery'
```

## Related

- [Installation](Installation) - Setup guide
- [Quick Start](Quick-Start) - Getting started
- [Performance & Caching](Performance-Caching) - Optimize performance
- [Plugin System Overview](Plugin-System-Overview) - All plugins
