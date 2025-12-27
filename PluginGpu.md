# Plugin: gpu

Display GPU usage, memory, and temperature with NVIDIA and macOS support.

## Screenshot

```
󰢮 45% | 409M                     # Usage and memory
󰢮  45% |  2.1G | 󰔏 72°C          # All metrics with icons
󰢮 78%                            # Warning - yellow
󰢮 95%                            # Critical - red
```

## Requirements

| Property | Value |
|----------|-------|
| **Platform** | macOS, Linux |
| **Dependencies** | `powerkit-gpu` binary (macOS), `nvidia-smi` (Linux NVIDIA) |
| **Content Type** | dynamic |
| **Presence** | conditional |

## macOS Native Binary

This plugin uses a native macOS binary for efficient GPU metric collection on Apple Silicon and Intel Macs.

| Property | Value |
|----------|-------|
| **Binary** | `bin/macos/powerkit-gpu` |
| **Source** | `bin/macos/powerkit-gpu.m` |
| **Frameworks** | IOKit, Foundation |

### Compilation

```bash
cd bin/macos && make powerkit-gpu
```

### Fallback

If the binary is not available, the plugin returns `inactive` state on macOS.

## Installation

### Linux with NVIDIA GPU

```bash
# Install NVIDIA drivers (includes nvidia-smi)
sudo apt install nvidia-driver-XXX  # Ubuntu/Debian
sudo dnf install akmod-nvidia       # Fedora
```

### macOS

The plugin uses the bundled `powerkit-gpu` native binary. No additional installation required if pre-compiled.

## Quick Start

```bash
set -g @powerkit_plugins "gpu"
```

## Configuration Example

```bash
set -g @powerkit_plugins "gpu"

# Metrics to display: usage, memory, temp, all, or comma-separated
set -g @powerkit_plugin_gpu_metric "usage,memory"
set -g @powerkit_plugin_gpu_separator " | "
set -g @powerkit_plugin_gpu_show_metric_icons "true"

# Memory format: memory_use, memory_usage, memory_percentage
set -g @powerkit_plugin_gpu_memory_format "memory_use"

# Icons
set -g @powerkit_plugin_gpu_icon "󰢮"
set -g @powerkit_plugin_gpu_icon_usage ""
set -g @powerkit_plugin_gpu_icon_memory ""
set -g @powerkit_plugin_gpu_icon_temp "󰔏"

# Thresholds - Usage (%)
set -g @powerkit_plugin_gpu_usage_warning_threshold "70"
set -g @powerkit_plugin_gpu_usage_critical_threshold "90"

# Thresholds - Memory (% of allocation)
set -g @powerkit_plugin_gpu_memory_warning_threshold "70"
set -g @powerkit_plugin_gpu_memory_critical_threshold "90"

# Thresholds - Temperature (°C)
set -g @powerkit_plugin_gpu_temp_warning_threshold "70"
set -g @powerkit_plugin_gpu_temp_critical_threshold "85"

# Cache
set -g @powerkit_plugin_gpu_cache_ttl "3"
```

## Options Reference

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_plugin_gpu_metric` | string | `usage,memory` | Metrics: `usage`, `memory`, `temp`, `all`, or comma-separated |
| `@powerkit_plugin_gpu_separator` | string | ` \| ` | Separator between metrics |
| `@powerkit_plugin_gpu_show_metric_icons` | bool | `true` | Show icons next to each metric |
| `@powerkit_plugin_gpu_memory_format` | string | `memory_use` | Memory format: `memory_use`, `memory_usage`, `memory_percentage` |
| `@powerkit_plugin_gpu_icon` | icon | `󰢮` | Main plugin icon |
| `@powerkit_plugin_gpu_icon_usage` | icon | `` | Usage metric icon |
| `@powerkit_plugin_gpu_icon_memory` | icon | `` | Memory metric icon |
| `@powerkit_plugin_gpu_icon_temp` | icon | `󰔏` | Temperature metric icon |
| `@powerkit_plugin_gpu_usage_warning_threshold` | number | `70` | Usage warning threshold (%) |
| `@powerkit_plugin_gpu_usage_critical_threshold` | number | `90` | Usage critical threshold (%) |
| `@powerkit_plugin_gpu_memory_warning_threshold` | number | `70` | Memory warning threshold (%) |
| `@powerkit_plugin_gpu_memory_critical_threshold` | number | `90` | Memory critical threshold (%) |
| `@powerkit_plugin_gpu_temp_warning_threshold` | number | `70` | Temperature warning threshold (°C) |
| `@powerkit_plugin_gpu_temp_critical_threshold` | number | `85` | Temperature critical threshold (°C) |
| `@powerkit_plugin_gpu_cache_ttl` | number | `3` | Cache duration in seconds |
| `@powerkit_plugin_gpu_show_only_on_threshold` | bool | `false` | Only show when threshold exceeded |

## Metric Options

| Value | Description | Example |
|-------|-------------|---------|
| `usage` | GPU utilization percentage | `45%` |
| `memory` | GPU memory (format configurable) | `409M` or `409M / 4.1G` |
| `temp` | GPU temperature | `72°C` |
| `all` | All three metrics | Shorthand for `usage,memory,temp` |

## Memory Format Options

| Format | Description | Example |
|--------|-------------|---------|
| `memory_use` | Used memory only (default) | `409M` |
| `memory_usage` | Used / Total | `409M / 4.1G` |
| `memory_percentage` | Percentage of allocation | `10%` |

## States

| State | Condition | Visibility |
|-------|-----------|------------|
| `active` | GPU detected and readable | Visible |
| `inactive` | No discrete GPU found | Hidden |

## Health Levels

Health is determined by the worst status across all displayed metrics.

| Level | Condition | Color |
|-------|-----------|-------|
| `ok` | All metrics below warning thresholds | Green |
| `warning` | Any metric between warning and critical | Yellow |
| `error` | Any metric above critical threshold | Red |

## Context Values

| Context | Description |
|---------|-------------|
| `idle` | GPU usage is 0% |
| `light` | GPU usage < 30% |
| `moderate` | GPU usage 30-70% |
| `heavy` | GPU usage > 70% |

## Examples

### Minimal Configuration

```bash
set -g @powerkit_plugins "gpu"
```

### Show All Metrics

```bash
set -g @powerkit_plugins "gpu"
set -g @powerkit_plugin_gpu_metric "all"
```

### Usage Only

```bash
set -g @powerkit_plugins "gpu"
set -g @powerkit_plugin_gpu_metric "usage"
```

### Memory with Percentage

```bash
set -g @powerkit_plugins "gpu"
set -g @powerkit_plugin_gpu_metric "memory"
set -g @powerkit_plugin_gpu_memory_format "memory_percentage"
```

### Detailed Memory Display

```bash
set -g @powerkit_plugins "gpu"
set -g @powerkit_plugin_gpu_metric "memory"
set -g @powerkit_plugin_gpu_memory_format "memory_usage"
```

### Without Metric Icons

```bash
set -g @powerkit_plugins "gpu"
set -g @powerkit_plugin_gpu_metric "usage,temp"
set -g @powerkit_plugin_gpu_show_metric_icons "false"
```

### Custom Separator

```bash
set -g @powerkit_plugins "gpu"
set -g @powerkit_plugin_gpu_metric "usage,memory,temp"
set -g @powerkit_plugin_gpu_separator " - "
```

### Gaming/ML Thresholds

```bash
set -g @powerkit_plugins "gpu"
set -g @powerkit_plugin_gpu_usage_warning_threshold "80"
set -g @powerkit_plugin_gpu_usage_critical_threshold "95"
set -g @powerkit_plugin_gpu_temp_warning_threshold "75"
set -g @powerkit_plugin_gpu_temp_critical_threshold "90"
```

### Show Only When Active

```bash
set -g @powerkit_plugins "gpu"
set -g @powerkit_plugin_gpu_show_only_on_threshold "true"
set -g @powerkit_plugin_gpu_usage_warning_threshold "10"
```

## Platform Support

| Platform | Method | Metrics | Notes |
|----------|--------|---------|-------|
| Linux + NVIDIA | `nvidia-smi` | Usage, Memory, Temp | Full support |
| Linux + AMD | Not supported | - | Future enhancement |
| macOS | `powerkit-gpu` | Usage, Memory, Temp | Apple Silicon and Intel |

## NVIDIA GPU Commands

The plugin uses these nvidia-smi queries:

```bash
# GPU utilization
nvidia-smi --query-gpu=utilization.gpu --format=csv,noheader,nounits

# Memory used/total
nvidia-smi --query-gpu=memory.used --format=csv,noheader,nounits
nvidia-smi --query-gpu=memory.total --format=csv,noheader,nounits

# Temperature
nvidia-smi --query-gpu=temperature.gpu --format=csv,noheader,nounits
```

## Troubleshooting

### GPU Not Detected

1. Check if nvidia-smi works (Linux):
   ```bash
   nvidia-smi
   ```

2. Check if powerkit-gpu binary exists (macOS):
   ```bash
   ls -la ~/.tmux/plugins/tmux-powerkit/bin/macos/powerkit-gpu
   ```

3. Compile the binary if missing (macOS):
   ```bash
   cd ~/.tmux/plugins/tmux-powerkit/bin/macos && make powerkit-gpu
   ```

### Plugin Shows "Inactive"

- Normal on laptops without discrete GPU
- Normal on systems with integrated graphics only
- Verify GPU detection commands work

### Multi-GPU Systems

Currently shows data for the first GPU only. Multi-GPU selection is a future enhancement.

## Performance Notes

- nvidia-smi is relatively fast (~10-50ms)
- Default cache TTL is 3 seconds
- Higher cache_ttl recommended for battery-powered devices

## Related Plugins

- [PluginCpu](PluginCpu) - CPU usage monitoring
- [PluginMemory](PluginMemory) - Memory usage
- [PluginTemperature](PluginTemperature) - CPU temperature
- [PluginFan](PluginFan) - Fan speed monitoring
