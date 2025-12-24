# Plugin: gpu

Display GPU usage, memory, and temperature with NVIDIA and macOS support.

## Screenshot

```
 45%      # Normal - green/ok
 78%      # Warning - yellow
 95%      # Critical - red
```

## Requirements

| Property | Value |
|----------|-------|
| **Platform** | macOS, Linux |
| **Dependencies** | `nvidia-smi` (NVIDIA GPUs), `ioreg` (macOS) |
| **Content Type** | dynamic |
| **Presence** | conditional |

## Installation

```bash
# Linux with NVIDIA GPU
# Install NVIDIA drivers (includes nvidia-smi)
sudo apt install nvidia-driver-XXX  # Ubuntu/Debian
sudo dnf install akmod-nvidia       # Fedora

# macOS - ioreg is built-in
# Note: macOS GPU monitoring is limited
```

## Quick Start

```bash
# Enable plugin
set -g @powerkit_plugins "gpu"
```

## Configuration Example

```bash
# Enable plugin
set -g @powerkit_plugins "gpu"

# Display options
set -g @powerkit_plugin_gpu_show_percentage "true"
set -g @powerkit_plugin_gpu_metric "usage"

# Thresholds
set -g @powerkit_plugin_gpu_warning_threshold "70"
set -g @powerkit_plugin_gpu_critical_threshold "90"

# Icon
set -g @powerkit_plugin_gpu_icon "󰢮"

# Cache duration (seconds)
set -g @powerkit_plugin_gpu_cache_ttl "3"
```

## Options Reference

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_plugin_gpu_show_percentage` | bool | `true` | Show percentage symbol (%) |
| `@powerkit_plugin_gpu_metric` | string | `usage` | Metric to display: `usage`, `memory`, or `temp` |
| `@powerkit_plugin_gpu_warning_threshold` | number | `70` | Warning threshold percentage |
| `@powerkit_plugin_gpu_critical_threshold` | number | `90` | Critical threshold percentage |
| `@powerkit_plugin_gpu_icon` | icon | `󰢮` | GPU icon |
| `@powerkit_plugin_gpu_cache_ttl` | number | `3` | Cache duration in seconds |
| `@powerkit_plugin_gpu_show_only_on_threshold` | bool | `false` | Only show when above warning threshold |

## States

| State | Condition | Visibility |
|-------|-----------|------------|
| `active` | GPU detected and readable | Visible |
| `inactive` | No discrete GPU found | Hidden |

## Health Levels

| Level | Condition | Color |
|-------|-----------|-------|
| `ok` | Usage below warning threshold | Green |
| `warning` | Usage between warning and critical | Yellow |
| `error` | Usage above critical threshold | Red |

## Context Values

| Context | Description |
|---------|-------------|
| `idle` | GPU usage is 0% |
| `light` | GPU usage < 30% |
| `moderate` | GPU usage 30-70% |
| `heavy` | GPU usage > 70% |

## Metric Types

### Usage (default)

Displays GPU utilization percentage:

```bash
set -g @powerkit_plugin_gpu_metric "usage"
```

Shows: ` 45%`

### Memory

Displays GPU memory utilization:

```bash
set -g @powerkit_plugin_gpu_metric "memory"
```

Shows: ` 65%`

### Temperature

Displays GPU temperature in Celsius:

```bash
set -g @powerkit_plugin_gpu_metric "temp"
```

Shows: ` 72°C`

## Platform Support

| Platform | Method | Metrics | Notes |
|----------|--------|---------|-------|
| Linux + NVIDIA | `nvidia-smi` | Usage, Memory, Temp | Full support |
| Linux + AMD | Not supported | - | Future enhancement |
| macOS | `ioreg` | Limited | Basic detection only |

## Examples

### Minimal Configuration

```bash
set -g @powerkit_plugins "gpu"
```

### Monitor GPU Memory

```bash
set -g @powerkit_plugins "gpu"
set -g @powerkit_plugin_gpu_metric "memory"
```

### Monitor GPU Temperature

```bash
set -g @powerkit_plugins "gpu"
set -g @powerkit_plugin_gpu_metric "temp"
```

### Custom Thresholds for Gaming/ML

```bash
set -g @powerkit_plugins "gpu"
set -g @powerkit_plugin_gpu_warning_threshold "80"
set -g @powerkit_plugin_gpu_critical_threshold "95"
```

### Show Only When Under Load

```bash
set -g @powerkit_plugins "gpu"
set -g @powerkit_plugin_gpu_show_only_on_threshold "true"
set -g @powerkit_plugin_gpu_warning_threshold "10"
```

## NVIDIA GPU Commands

The plugin uses these nvidia-smi queries:

```bash
# GPU utilization
nvidia-smi --query-gpu=utilization.gpu --format=csv,noheader,nounits

# Memory utilization
nvidia-smi --query-gpu=utilization.memory --format=csv,noheader,nounits

# Temperature
nvidia-smi --query-gpu=temperature.gpu --format=csv,noheader,nounits
```

## Troubleshooting

### GPU Not Detected

1. Check if nvidia-smi works:
   ```bash
   nvidia-smi
   ```

2. Verify NVIDIA drivers are installed:
   ```bash
   # Linux
   lsmod | grep nvidia
   nvidia-smi --version
   ```

3. Check GPU device:
   ```bash
   # Linux
   lspci | grep -i vga
   lspci | grep -i nvidia

   # macOS
   system_profiler SPDisplaysDataType
   ```

### Plugin Shows "Inactive"

- Plugin has `conditional` presence - hidden when no GPU detected
- Normal on laptops without discrete GPU
- Normal on systems with integrated graphics only

### Wrong Values on Multi-GPU Systems

The plugin shows data for the first GPU only. To monitor a specific GPU:

```bash
# Modify nvidia-smi query to target specific GPU
nvidia-smi -i 0  # GPU 0
nvidia-smi -i 1  # GPU 1
```

Currently, the plugin doesn't support multi-GPU selection (future enhancement).

### macOS Support Limitations

- macOS GPU monitoring is very limited
- ioreg provides basic info but not detailed metrics
- Consider using third-party tools like:
  - iStat Menus
  - Intel Power Gadget
  - Activity Monitor

### Permission Errors

If nvidia-smi requires elevated permissions:

```bash
# Check current permissions
ls -l $(which nvidia-smi)

# Add user to video group (Linux)
sudo usermod -aG video $USER
# Log out and back in
```

## Performance Notes

- nvidia-smi is relatively fast (~10-50ms)
- Default cache TTL is 3 seconds
- Higher cache_ttl recommended for battery-powered devices

## Use Cases

### Machine Learning Monitoring

Monitor GPU during training:

```bash
set -g @powerkit_plugins "gpu,memory,cpu"
set -g @powerkit_plugin_gpu_metric "usage"
set -g @powerkit_plugin_gpu_cache_ttl "1"
```

### Gaming Performance

Track GPU load and temperature:

```bash
set -g @powerkit_plugins "gpu,temperature"
set -g @powerkit_plugin_gpu_metric "usage"
set -g @powerkit_plugin_gpu_warning_threshold "80"
```

### Server Monitoring

Combined GPU metrics:

```bash
# Terminal 1: GPU usage
set -g @powerkit_plugins "gpu"
set -g @powerkit_plugin_gpu_metric "usage"

# Terminal 2: GPU temp
set -g @powerkit_plugins "gpu"
set -g @powerkit_plugin_gpu_metric "temp"
```

## Future Enhancements

- AMD GPU support (ROCm)
- Intel GPU support
- Multi-GPU selection
- Combined metrics display
- macOS Metal API support

## Related Plugins

- [PluginCpu](PluginCpu) - CPU usage monitoring
- [PluginMemory](PluginMemory) - Memory usage
- [PluginTemperature](PluginTemperature) - CPU temperature
- [PluginFan](PluginFan) - Fan speed monitoring
