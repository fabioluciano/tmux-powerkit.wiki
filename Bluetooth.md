# Bluetooth Plugin

Monitor Bluetooth status in your status bar.

## Overview

The Bluetooth plugin displays Bluetooth connectivity status. Useful for monitoring wireless device connections on laptops and desktops.

## Configuration

### Basic Setup

```bash
set -g @theme_plugins 'bluetooth'
```

### Icon

Customize the Bluetooth icon:

```bash
# Default
set -g @theme_plugin_bluetooth_icon ' '

# Alternative icons
set -g @theme_plugin_bluetooth_icon ' '
set -g @theme_plugin_bluetooth_icon '🔵 '
set -g @theme_plugin_bluetooth_icon ' '
```

### Accent Color

Change the accent color:

```bash
# Default: cyan
set -g @theme_plugin_bluetooth_accent_color 'cyan'

# Other colors: red, green, yellow, blue, magenta, white
set -g @theme_plugin_bluetooth_accent_color 'blue'
```

### Cache TTL

Adjust update frequency:

```bash
# Default: 5 seconds
set -g @theme_plugin_bluetooth_cache_ttl 5

# More frequent updates
set -g @theme_plugin_bluetooth_cache_ttl 2

# Less frequent (save resources)
set -g @theme_plugin_bluetooth_cache_ttl 10
```

## Output Format

Displays Bluetooth status:

```
 ON       # Bluetooth is enabled
```

## Conditional Display

The Bluetooth plugin is **conditional** - it only appears when:
- ✅ Bluetooth is powered on
- ✅ Bluetooth hardware is available

The plugin is **hidden** when:
- ❌ Bluetooth is powered off
- ❌ No Bluetooth hardware detected
- ❌ Bluetooth service is disabled

This keeps your status bar clean when Bluetooth is not in use.

## Platform Support

| Platform | Detection Method | Status |
|----------|-----------------|--------|
| macOS | `blueutil` or `system_profiler` | ✅ Full |
| Linux | `bluetoothctl` or `hcitool` | ✅ Full |
| BSD | `bluetooth-cli` | ⚠️ Limited |

### macOS Setup

The plugin works best with `blueutil`:

```bash
# Install via Homebrew
brew install blueutil
```

**Fallback**: Uses `system_profiler SPBluetoothDataType` if `blueutil` not installed (slower).

### Linux Requirements

Requires BlueZ (usually pre-installed):

```bash
# Ubuntu/Debian
sudo apt install bluez

# Fedora/RHEL
sudo dnf install bluez

# Arch
sudo pacman -S bluez
```

Ensure Bluetooth service is running:
```bash
sudo systemctl start bluetooth
```

## Detection Logic

### macOS
1. Checks `blueutil -p` (if installed)
2. Falls back to `system_profiler SPBluetoothDataType`

### Linux
1. Checks `bluetoothctl show` for power status
2. Falls back to `hcitool dev`

Returns status only when powered on.

## Complete Example

```bash
# Enable Bluetooth monitoring
set -g @theme_plugins 'datetime,wifi,bluetooth,battery'

# Custom Bluetooth icon
set -g @theme_plugin_bluetooth_icon ' '

# Blue accent color
set -g @theme_plugin_bluetooth_accent_color 'blue'

# Update every 10 seconds
set -g @theme_plugin_bluetooth_cache_ttl 10
```

## Use Cases

### Wireless Peripherals
Monitor Bluetooth for wireless keyboards, mice, headphones:
```bash
set -g @theme_plugins 'bluetooth,battery,wifi'
```

### Audio Devices
Track Bluetooth status when using wireless headphones:
```bash
set -g @theme_plugins 'bluetooth,volume,spotify'
```

### Mobile Work
Monitor all wireless connections:
```bash
set -g @theme_plugins 'wifi,bluetooth,vpn,battery'
```

## Troubleshooting

### Bluetooth not showing (but enabled)

1. **Verify Bluetooth is on**:
   ```bash
   # macOS
   blueutil -p  # Should return 1
   
   # Linux
   bluetoothctl show | grep Powered
   ```

2. **Test plugin directly**:
   ```bash
   ~/.tmux/plugins/tmux-tokyo-night/src/plugin/bluetooth.sh
   ```

3. **Check dependencies**:
   ```bash
   # macOS
   which blueutil
   
   # Linux
   which bluetoothctl
   ```

### Shows when Bluetooth is off

- **Cache**: Wait for cache TTL to expire
- **Service issue**: Bluetooth service may be confused; restart it
- **Manual check**: Verify actual Bluetooth state in system settings

### Plugin always hidden

Ensure:
- Bluetooth hardware is present
- Bluetooth is actually powered on
- Required tools are installed (`blueutil` on macOS, `bluez` on Linux)
- Bluetooth service is running (Linux)

### macOS: Slow detection

- **Install blueutil**: Faster than `system_profiler`
  ```bash
  brew install blueutil
  ```
- **Increase cache**: Set higher `cache_ttl` to reduce frequency

## Performance

- **Update frequency**: Configurable via `cache_ttl` (default: 5s)
- **Cache**: Cached to avoid constant system queries
- **CPU impact**: 
  - With `blueutil` (macOS): Very low
  - With `system_profiler` (macOS): Low
  - With `bluetoothctl` (Linux): Very low

## Connected Devices

**Note**: The plugin currently shows only Bluetooth power status (ON/OFF), not individual connected devices.

For device information, you can check manually:
```bash
# macOS
blueutil --connected

# Linux
bluetoothctl devices
```

Future enhancement: Display connected device count or names.

## Tips

1. **Auto-hide**: Plugin disappears when Bluetooth is off (clean status bar)
2. **Battery saver**: Seeing Bluetooth on reminds you to turn it off to save battery
3. **Install blueutil**: Faster and more reliable on macOS
4. **Service status**: On Linux, ensure `bluetooth.service` is enabled
5. **Combine with battery**: Track wireless status and battery together

## Related

- [WiFi Plugin](WiFi) - Monitor WiFi connection
- [Battery Plugin](Battery) - Monitor battery level
- [VPN Plugin](VPN) - Monitor VPN status
- [Volume Plugin](Volume) - Monitor audio settings
