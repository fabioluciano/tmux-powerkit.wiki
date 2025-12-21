# Bluetooth Plugin

Monitor Bluetooth status in your status bar.

## Overview

The Bluetooth plugin displays Bluetooth connectivity status and connected device information. Useful for monitoring wireless device connections on laptops and desktops.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `bluetoothctl` (Linux) | Yes (Linux) | BlueZ Bluetooth management tool |
| `blueutil` (macOS) | Yes (macOS) | Bluetooth command-line tool |

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_bluetooth_icon` | `󰂯` | Icon when on |
| `@powerkit_plugin_bluetooth_icon_off` | `󰂲` | Icon when off |
| `@powerkit_plugin_bluetooth_icon_connected` | `󰂱` | Icon when device connected |
| `@powerkit_plugin_bluetooth_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_bluetooth_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_bluetooth_off_accent_color` | `disabled` | Accent color when off |
| `@powerkit_plugin_bluetooth_off_accent_color_icon` | `disabled` | Icon color when off |
| `@powerkit_plugin_bluetooth_connected_accent_color` | `secondary` | Accent color when connected |
| `@powerkit_plugin_bluetooth_connected_accent_color_icon` | `success` | Icon color when connected |
| `@powerkit_plugin_bluetooth_show_device` | `true` | Show connected device name |
| `@powerkit_plugin_bluetooth_show_battery` | `true` | Show battery level if available |
| `@powerkit_plugin_bluetooth_battery_type` | `min` | Battery display mode: `min`, `left`, `right`, `case`, or `all` |
| `@powerkit_plugin_bluetooth_format` | `all` | Display format: `first`, `count`, or `all` |
| `@powerkit_plugin_bluetooth_max_length` | `25` | Max device name length |
| `@powerkit_plugin_bluetooth_cache_ttl` | `20` | Cache time in seconds |

## Configuration Examples

### Basic Setup

```bash
set -g @powerkit_plugins 'bluetooth'
```

### Show Device Information

```bash
# Show connected device name
set -g @powerkit_plugin_bluetooth_show_device 'true'

# Show device battery level
set -g @powerkit_plugin_bluetooth_show_battery 'true'
```

### Battery Display Mode (TWS Earbuds / AirPods)

For devices with multiple batteries (Left, Right, Case), choose which to display:

```bash
# Show minimum battery between Left/Right earbuds (default, ignores Case)
set -g @powerkit_plugin_bluetooth_battery_type 'min'

# Show all batteries (L:68% / R:67% / C:60%)
set -g @powerkit_plugin_bluetooth_battery_type 'all'

# Show only left earbud
set -g @powerkit_plugin_bluetooth_battery_type 'left'

# Show only right earbud
set -g @powerkit_plugin_bluetooth_battery_type 'right'

# Show only case battery
set -g @powerkit_plugin_bluetooth_battery_type 'case'
```

**Examples:**
- `min`: `AirPods Pro (67%)` - Shows the lower battery between earbuds
- `all`: `AirPods Pro (L:68% / R:67% / C:60%)` - Shows all batteries
- `left`: `AirPods Pro (L:68%)` - Shows only left earbud
- `case`: `AirPods Pro (Case:60%)` - Shows only case battery

### Display Format

```bash
# Show first device only
set -g @powerkit_plugin_bluetooth_format 'first'

# Show count of connected devices
set -g @powerkit_plugin_bluetooth_format 'count'

# Show all devices (default)
set -g @powerkit_plugin_bluetooth_format 'all'
set -g @powerkit_plugin_bluetooth_max_length '30'
```

### Custom Icons and Colors

```bash
# Custom icons for different states
set -g @powerkit_plugin_bluetooth_icon ''
set -g @powerkit_plugin_bluetooth_icon_off ''
set -g @powerkit_plugin_bluetooth_icon_connected ''

# Different colors for different states
set -g @powerkit_plugin_bluetooth_accent_color 'primary'
set -g @powerkit_plugin_bluetooth_connected_accent_color 'success'
set -g @powerkit_plugin_bluetooth_off_accent_color 'gray'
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

| Platform | Detection Method | Status | Battery Support |
|----------|-----------------|--------|-----------------|
| macOS | `blueutil` + `system_profiler` | ✅ Full | ✅ Full (AirPods, Magic Mouse, etc.) |
| Linux | `bluetoothctl` / `hcitool` | ✅ Full | ❌ Not available |
| BSD | Limited | ⚠️ Partial | ❌ Not available |

**Battery Support on macOS:**
- **AirPods/AirPods Pro**: ✅ Full support (shows Case, Left, or Right battery level)
- **Beats by Apple**: ✅ Full support
- **Magic Mouse/Keyboard/Trackpad**: ✅ Full support
- **Other devices**: ⚠️ Limited - depends on device capabilities

**Requirements for macOS:**
- `blueutil` (recommended): `brew install blueutil`
- `system_profiler` (built-in) - provides battery info for AirPods and similar devices

The plugin automatically combines data from both `blueutil` and `system_profiler` to provide the best battery information available for your devices.

## Battery Information

The plugin can display battery levels for connected Bluetooth devices when available.

### Devices That Report Battery

✅ **Full Support (via system_profiler):**
- Apple AirPods/AirPods Pro/AirPods Max (Case, Left, Right percentages)
- Beats by Apple headphones
- Apple Magic Mouse/Keyboard/Trackpad
- Other Apple Bluetooth accessories

❌ **Not Accessible via Command Line:**
- Most third-party Bluetooth headphones/earbuds
- Non-Apple Bluetooth devices

**Important Note:** Many Bluetooth devices show battery level in the macOS menu bar, but this information is **NOT accessible via command-line tools**. The macOS menu bar uses private APIs that `blueutil` and `system_profiler` cannot access.

**Examples of devices that show in menu bar but not in terminal:**
- Sony WH-1000XM series
- Bose QuietComfort series
- Most TWS earbuds from Samsung, Jabra, etc.
- Generic Bluetooth headphones

This is a macOS limitation, not a plugin issue. Only Apple devices and a few specific models expose battery information through the Bluetooth HFP (Hands-Free Profile) in a way that's accessible to command-line tools.

### Troubleshooting: "Why doesn't my device show battery?"

**Q: My device shows battery in the macOS menu bar, but not in tmux. Why?**

**A:** macOS uses **private CoreBluetooth APIs** for the menu bar that aren't accessible via command-line tools. The plugin can only show battery for devices that report it through:
- `system_profiler SPBluetoothDataType` (Apple devices)
- `blueutil --info` (some HFP-compliant devices)

**To check if your device is supported:**

```bash
# Check system_profiler
system_profiler SPBluetoothDataType | grep -A 5 "Your Device Name" | grep Battery

# Check blueutil
blueutil --info <mac-address> | grep -i battery
```

If neither command shows battery information, it's not accessible via terminal.

### Display Format

When battery is available:

```bash
# Single device with battery
󰂱 AirPods Pro (85%)

# Multiple devices
󰂱 AirPods Pro (85%), Magic Mouse (92%)

# Device without battery
󰂱 RETRO NANO
```

## Platform Setup

### macOS

The plugin works best with `blueutil`:

```bash
# Install via Homebrew
brew install blueutil
```

**Fallback**: Uses `system_profiler SPBluetoothDataType` if `blueutil` not installed (slower).

### Linux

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
set -g @powerkit_plugins 'datetime,wifi,bluetooth,battery'

# Custom Bluetooth icon
set -g @powerkit_plugin_bluetooth_icon ' '

# Blue accent color
set -g @powerkit_plugin_bluetooth_accent_color 'primary'

# Update every 10 seconds
set -g @powerkit_plugin_bluetooth_cache_ttl 10
```

## Use Cases

### Wireless Peripherals
Monitor Bluetooth for wireless keyboards, mice, headphones:
```bash
set -g @powerkit_plugins 'bluetooth,battery,wifi'
```

### Audio Devices
Track Bluetooth status when using wireless headphones:
```bash
set -g @powerkit_plugins 'bluetooth,volume,spotify'
```

### Mobile Work
Monitor all wireless connections:
```bash
set -g @powerkit_plugins 'wifi,bluetooth,vpn,battery'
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
   ~/.tmux/plugins/tmux-powerkit/src/plugin/bluetooth.sh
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
