# Camera Plugin

Monitor camera activity and display current status in your status bar.

## Overview

The camera plugin monitors camera activity in real-time and displays the current status in your tmux status bar. It detects whether the camera is actively capturing images/video or remains idle using cross-platform detection methods.

**⚠️ macOS Limitation**: This plugin is **disabled on macOS** due to privacy protection limitations and unreliable detection methods. macOS users should rely on the system's built-in orange camera indicator.

**🔄 Conditional Plugin**: By default, this plugin only appears when the camera is active, showing "ON" in red colors. When inactive, it remains completely hidden to keep your status bar clean.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `lsof` or `fuser` (Linux) | No (Linux) | Process monitoring tools (optional for enhanced detection) |

Note: Camera detection works using system process monitoring. No special dependencies required on macOS (uses built-in process detection).

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_camera_icon` | `` | Camera icon |
| `@powerkit_plugin_camera_accent_color` | `secondary` | Default accent color (when inactive) |
| `@powerkit_plugin_camera_accent_color_icon` | `active` | Default icon accent color (when inactive) |
| `@powerkit_plugin_camera_active_accent_color` | `error` | Accent color when camera is active |
| `@powerkit_plugin_camera_active_accent_color_icon` | `error-strong` | Icon color when camera is active |
| `@powerkit_plugin_camera_show` | `on` | Show mode |
| `@powerkit_plugin_camera_cache_ttl` | `1` | Cache time in seconds |
| `@powerkit_plugin_camera_show_when_inactive` | `false` | Show plugin even when camera is off |

## Configuration Examples

### Basic Setup

```bash
set -g @powerkit_plugins 'camera'
```

### Custom Active Colors

```bash
# Custom colors when camera is active
set -g @powerkit_plugin_camera_active_accent_color 'warning'
set -g @powerkit_plugin_camera_active_accent_color_icon 'warning-strong'
```

### Always Visible

```bash
# Show camera status even when inactive (shows icon)
set -g @powerkit_plugin_camera_show_when_inactive 'true'
```

### Custom Inactive Colors

```bash
# Custom colors when camera is inactive (only if show_when_inactive=true)
set -g @powerkit_plugin_camera_accent_color 'success'
set -g @powerkit_plugin_camera_accent_color_icon 'success'
```

### Performance Tuning

```bash
# Ultra-fast updates (more responsive, more CPU usage)
set -g @powerkit_plugin_camera_cache_ttl 1

# Balanced updates (default - good performance)
set -g @powerkit_plugin_camera_cache_ttl 2

# Slower updates (less CPU usage) 
set -g @powerkit_plugin_camera_cache_ttl 5
```

## Output Format

The plugin displays different states based on camera status:

```
ON          # Camera is actively recording/capturing (red background)
📷          # Camera is inactive but plugin visible (only if show_when_inactive=true)
(hidden)    # Camera is inactive (default behavior - plugin completely hidden)
```

## Platform Support

| Platform | Detection Method | Status |
|----------|-----------------|--------|
| macOS | Process monitoring (`cameracaptured`, `appleh16camerad`, `VDCAssistant`) | ✅ Full |
| Linux | V4L2 devices, `lsof`, `fuser`, process monitoring | ✅ Full |
| BSD | Limited detection | ⚠️ Partial |

## Detection Methods

### macOS Detection (Optimized)
The plugin monitors camera-related system processes with fast detection:
- **VDCAssistant**: Primary detection method (most reliable and fastest)
- **appleh16camerad**: Hardware camera daemon monitoring (single CPU check)
- **cameracaptured**: Capture process monitoring

Detection is optimized for speed with no artificial delays.

### Linux Detection  
Multiple detection methods for comprehensive coverage:
- **V4L2 Devices**: Monitors `/dev/video*` device access
- **Process Monitoring**: Detects camera apps (Chrome, Firefox, OBS, etc.)
- **File Descriptors**: Scans process file descriptors for video devices
- **System Tools**: Uses `lsof`, `fuser` for device access detection

## Complete Example

```bash
# Enable camera plugin
set -g @powerkit_plugins 'datetime,camera,wifi'

# Custom active colors (when camera is ON)
set -g @powerkit_plugin_camera_active_accent_color 'warning'
set -g @powerkit_plugin_camera_active_accent_color_icon 'warning-strong'

# Show camera icon even when inactive
set -g @powerkit_plugin_camera_show_when_inactive 'true'

# Custom inactive colors (when show_when_inactive=true)
set -g @powerkit_plugin_camera_accent_color 'success'
set -g @powerkit_plugin_camera_accent_color_icon 'success'

# Ultra-responsive updates
set -g @powerkit_plugin_camera_cache_ttl 1
```

## Troubleshooting

### Camera not detected

1. **Test camera detection directly**:
   ```bash
   ~/.config/tmux/plugins/tmux-powerkit/src/plugin/camera.sh
   ```

2. **macOS - Check processes**:
   ```bash
   ps aux | grep -E "(cameracaptured|appleh16camerad|VDCAssistant)"
   ```

3. **Linux - Check video devices**:
   ```bash
   ls -la /dev/video*
   lsof /dev/video*
   ```

### Plugin not showing

1. **Verify plugin is enabled**:
   ```bash
   tmux show-options -g | grep @powerkit_plugins
   ```

2. **Check if camera is active** (default hides when inactive):
   ```bash
   # Enable always-visible mode to test
   set -g @powerkit_plugin_camera_show_when_inactive 'true'
   ```

3. **Check permissions** (Linux):
   ```bash
   groups $USER | grep video
   ```

### Performance issues

- **Increase cache TTL**: Use higher values like `5` or `10` seconds
- **Check system load**: Camera detection uses minimal resources but high frequency can impact performance

## Performance

- **Update frequency**: Configurable via `cache_ttl` (default: 1s for responsiveness)
- **Cache**: Cached results to minimize system calls
- **CPU impact**: Very low (optimized process monitoring with no delays)
- **Memory usage**: Minimal
- **Responsiveness**: Optimized for fast camera state changes

## Privacy & Security

This plugin **only monitors system processes and device access patterns**. It does not:
- Access camera data or streams
- Capture images or video
- Compromise privacy in any way
- Store or transmit any camera information

## Important Notes

1. **Active State Display**: When camera is active, shows "ON" text in red colors (no icon)
2. **Inactive State**: Plugin is completely hidden by default (clean status bar)
3. **Color Customization**: Active colors are fully customizable via `active_accent_color` options
4. **Fast Detection**: Optimized for quick response to camera state changes
5. **Cross-Platform**: Works on macOS and Linux with different detection methods

## Tips

1. **Fast Response**: 1-2 seconds cache TTL provides excellent responsiveness
2. **Privacy Awareness**: The red "ON" clearly indicates when camera is active
3. **Clean Status Bar**: Default hidden-when-inactive keeps display minimal
4. **Testing**: Use `show_when_inactive=true` during setup to verify detection
5. **Color Themes**: Customize active colors to match your preferred color scheme

## Related

- [Quick Start](Quick-Start) - Basic setup examples  
- [AudioDevices Plugin](AudioDevices) - Monitor audio input/output
- [Performance & Caching](Performance-Caching) - Optimize cache settings