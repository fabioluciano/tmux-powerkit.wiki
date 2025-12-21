# GPU Plugin

Display GPU utilization and memory usage.

## Overview

The GPU plugin shows current GPU usage percentage and optionally memory consumption. Supports NVIDIA, AMD, and Intel GPUs on Linux.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `nvidia-smi` or `rocm-smi` | At least one | NVIDIA or AMD GPU monitoring tool (GPU vendor-specific) |

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_gpu_icon` | `󰢮` | Default GPU icon |
| `@powerkit_plugin_gpu_icon_nvidia` | `󱄄` | NVIDIA icon |
| `@powerkit_plugin_gpu_icon_amd` | `` | AMD icon |
| `@powerkit_plugin_gpu_icon_intel` | `` | Intel icon |
| `@powerkit_plugin_gpu_show_memory` | `false` | Show VRAM usage |
| `@powerkit_plugin_gpu_cache_ttl` | `5` | Cache duration in seconds |
| `@powerkit_plugin_gpu_warning_threshold` | `70` | Warning threshold % |
| `@powerkit_plugin_gpu_critical_threshold` | `90` | Critical threshold % |

## Supported GPUs

| GPU | Tool Required | Output |
|-----|---------------|--------|
| NVIDIA | `nvidia-smi` | Usage %, VRAM |
| AMD | `rocm-smi` | Usage %, Memory % |
| Intel | `intel_gpu_top` | Usage % |

## Display Examples

| Configuration | Output |
|---------------|--------|
| Default | `45%` |
| With memory | `45% 2.1/8.0G` |

## Usage Examples

### Basic Usage

```bash
set -g @powerkit_plugins 'gpu,cpu,memory'
```

### Show VRAM Usage (NVIDIA)

```bash
set -g @powerkit_plugin_gpu_show_memory "true"
# Shows: 45% 2.1/8.0G
```

### Custom Thresholds

```bash
set -g @powerkit_plugin_gpu_warning_threshold "60"
set -g @powerkit_plugin_gpu_critical_threshold "85"
```

## Platform Support

| Platform | Support |
|----------|---------|
| Linux (NVIDIA) | ✅ Full |
| Linux (AMD) | ✅ Full |
| Linux (Intel) | ⚠️ Requires permissions |
| macOS | ❌ Not supported |

> **Note:** macOS does not expose GPU utilization metrics without root privileges. The plugin will not display on macOS.

## Dependencies

### NVIDIA

```bash
# Usually included with NVIDIA drivers
nvidia-smi --version
```

### AMD (ROCm)

```bash
# Ubuntu/Debian
apt install rocm-smi

# Arch
pacman -S rocm-smi-lib
```

### Intel

```bash
# Ubuntu/Debian
apt install intel-gpu-tools

# Arch
pacman -S intel-gpu-tools

# May require video group membership
sudo usermod -a -G video $USER
```

## Notes

- **NVIDIA**: Most comprehensive support with usage and memory stats
- **AMD**: Requires ROCm drivers installed
- **Intel**: Requires `intel_gpu_top` with appropriate permissions
- **macOS**: Not supported (no user-accessible GPU metrics)
- Plugin is conditional - only displays when a supported GPU is detected
