# Camera Plugin

Monitor camera activity and display current status in your status bar.

## Overview

The camera plugin monitors camera activity in real-time and displays the current status in your tmux status bar. It detects whether the camera is actively capturing images/video or remains idle using cross-platform detection methods.

**🔄 Conditional Plugin**: By default, this plugin only appears when the camera is active. When inactive, it remains hidden to keep your status bar clean. This behavior can be changed with the `show_when_inactive` option.

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@theme_plugin_camera_icon` | `📷` | Icon when camera is inactive |
| `@theme_plugin_camera_icon_active` | `🔴` | Icon when camera is actively recording |
| `@theme_plugin_camera_accent_color` | `blue7` | Default accent color |
| `@theme_plugin_camera_accent_color_icon` | `blue0` | Default icon accent color |
| `@theme_plugin_camera_cache_ttl` | `5` | Cache time in seconds |
| `@theme_plugin_camera_show_when_inactive` | `false` | Show plugin even when camera is off |

## Configuration Examples

### Basic Setup

```bash
set -g @theme_plugins 'camera'
```

### Custom Icons

```bash
# Alternative icons
set -g @theme_plugin_camera_icon '📸'
set -g @theme_plugin_camera_icon_active '🟢'
```

### Always Visible

```bash
# Show camera status even when inactive
set -g @theme_plugin_camera_show_when_inactive 'true'
```

### Custom Colors

```bash
# Custom accent colors
set -g @theme_plugin_camera_accent_color 'red'
set -g @theme_plugin_camera_accent_color_icon 'red1'
```

### Performance Tuning

```bash
# Faster updates (more CPU usage)
set -g @theme_plugin_camera_cache_ttl 1

# Slower updates (less CPU usage) 
set -g @theme_plugin_camera_cache_ttl 5
```

## Output Format

The plugin displays different icons based on camera status:

```
🔴          # Camera is actively recording/capturing
📷          # Camera is available but inactive (only if show_when_inactive=true)
(hidden)    # Camera is inactive (default behavior)
```

## Platform Support

| Platform | Detection Method | Status |
|----------|-----------------|--------|
| macOS | Process monitoring (`cameracaptured`, `appleh16camerad`, `VDCAssistant`) | ✅ Full |
| Linux | V4L2 devices, `lsof`, `fuser`, process monitoring | ✅ Full |
| BSD | Limited detection | ⚠️ Partial |

## Detection Methods

### macOS Detection
The plugin monitors camera-related system processes:
- **cameracaptured**: Primary detection - monitors active capture sessions
- **appleh16camerad**: Hardware camera daemon monitoring  
- **VDCAssistant**: Video capture assistant

A camera is considered "active" when `cameracaptured` uses significant CPU (>2%).

### Linux Detection  
Multiple detection methods for comprehensive coverage:
- **V4L2 Devices**: Monitors `/dev/video*` device access
- **Process Monitoring**: Detects camera apps (Chrome, Firefox, OBS, etc.)
- **File Descriptors**: Scans process file descriptors for video devices
- **System Tools**: Uses `lsof`, `fuser` for device access detection

## Complete Example

```bash
# Enable camera plugin
set -g @theme_plugins 'datetime,camera,wifi'

# Custom icons
set -g @theme_plugin_camera_icon '📸'
set -g @theme_plugin_camera_icon_active '🟢'

# Show even when inactive
set -g @theme_plugin_camera_show_when_inactive 'true'

# Custom colors
set -g @theme_plugin_camera_accent_color 'green'
set -g @theme_plugin_camera_accent_color_icon 'green1'

# Fast updates
set -g @theme_plugin_camera_cache_ttl 2
```

## Troubleshooting

### Camera not detected

1. **Test camera detection directly**:
   ```bash
   ~/.config/tmux/plugins/tmux-tokyo-night/src/plugin/camera.sh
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
   tmux show-options -g | grep @theme_plugins
   ```

2. **Check if camera is active** (default hides when inactive):
   ```bash
   # Enable always-visible mode to test
   set -g @theme_plugin_camera_show_when_inactive 'true'
   ```

3. **Check permissions** (Linux):
   ```bash
   groups $USER | grep video
   ```

### Performance issues

- **Increase cache TTL**: Use higher values like `5` or `10` seconds
- **Check system load**: Camera detection uses minimal resources but high frequency can impact performance

## Performance

- **Update frequency**: Configurable via `cache_ttl` (default: 3s)
- **Cache**: Cached results to minimize system calls
- **CPU impact**: Very low (process monitoring only)
- **Memory usage**: Minimal

## Privacy & Security

This plugin **only monitors system processes and device access patterns**. It does not:
- Access camera data or streams
- Capture images or video
- Compromise privacy in any way
- Store or transmit any camera information

## Tips

1. **Balance performance**: 3-5 seconds cache TTL provides good responsiveness
2. **Privacy awareness**: The red dot (🔴) clearly indicates when camera is active
3. **Clean status bar**: Default hidden-when-inactive keeps display minimal
4. **Testing**: Use `show_when_inactive=true` during setup to verify detection

## Related

- [Quick Start](Quick-Start) - Basic setup examples  
- [AudioDevices Plugin](AudioDevices) - Monitor audio input/output
- [Performance & Caching](Performance-Caching) - Optimize cache settings