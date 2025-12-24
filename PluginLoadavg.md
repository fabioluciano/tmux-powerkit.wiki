# Plugin: loadavg

Display system load average with CPU core-relative thresholds for accurate system load monitoring.

## Screenshots

```
󰓅 1.25/8
󰓅 3.5/4
󰓅 0.8
```

## Requirements

| Property | Value |
|----------|-------|
| Platform | macOS, Linux, FreeBSD |
| Dependencies | `uptime` (built-in), `sysctl` (macOS), `nproc` (Linux) |
| Content Type | dynamic |
| Presence | always |

## Quick Start

```bash
# Add to your tmux configuration
set -g @powerkit_plugins "loadavg"

# Reload tmux configuration
tmux source-file ~/.tmux.conf
```

## Configuration Example

```bash
set -g @powerkit_plugins "loadavg"

# Display options
set -g @powerkit_plugin_loadavg_period "1"
set -g @powerkit_plugin_loadavg_show_cores "true"

# Icons
set -g @powerkit_plugin_loadavg_icon "󰓅"

# Thresholds (multiplied by number of cores)
set -g @powerkit_plugin_loadavg_warning_multiplier "0.7"
set -g @powerkit_plugin_loadavg_critical_multiplier "1.0"

# Cache
set -g @powerkit_plugin_loadavg_cache_ttl "10"
```

## Options Reference

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_plugin_loadavg_period` | string | `1` | Load average period: `1`, `5`, or `15` minutes |
| `@powerkit_plugin_loadavg_show_cores` | bool | `true` | Show number of CPU cores |
| `@powerkit_plugin_loadavg_icon` | icon | `󰓅` | Load average icon |
| `@powerkit_plugin_loadavg_warning_multiplier` | number | `0.7` | Warning threshold (cores × multiplier) |
| `@powerkit_plugin_loadavg_critical_multiplier` | number | `1.0` | Critical threshold (cores × multiplier) |
| `@powerkit_plugin_loadavg_cache_ttl` | number | `10` | Cache duration in seconds |

## States

| State | Condition |
|-------|-----------|
| `active` | Load average data available (always) |

## Health Levels

Thresholds are multiplied by CPU core count for accurate system load assessment.

| Level | Condition |
|-------|-----------|
| `ok` | Load < (warning_multiplier × cores) |
| `warning` | Load >= (warning_multiplier × cores) and < (critical_multiplier × cores) |
| `error` | Load >= (critical_multiplier × cores) |

## Context Values

| Context | Description |
|---------|-------------|
| `normal_load` | Load is within normal operating range |
| `high_load` | Load is elevated (warning threshold) |
| `critical_load` | Load is critically high (critical threshold) |

## Examples

### Basic Setup

```bash
set -g @powerkit_plugins "loadavg"
```

### Show 5-Minute Average

```bash
set -g @powerkit_plugins "loadavg"
set -g @powerkit_plugin_loadavg_period "5"
```

### Hide Core Count

```bash
set -g @powerkit_plugins "loadavg"
set -g @powerkit_plugin_loadavg_show_cores "false"
```

### Aggressive Thresholds

```bash
set -g @powerkit_plugins "loadavg"
set -g @powerkit_plugin_loadavg_warning_multiplier "0.5"
set -g @powerkit_plugin_loadavg_critical_multiplier "0.8"
```

### Combined System Monitoring

```bash
set -g @powerkit_plugins "cpu,loadavg,memory,disk"
```

## Understanding Load Average

Load average represents the average system load over a period. The three values shown by `uptime` represent:

- **1 minute**: Short-term load, good for detecting spikes
- **5 minutes**: Medium-term load, balanced view
- **15 minutes**: Long-term load, shows sustained usage

### Interpreting Values

On a system with **N cores**:

| Load Value | Status | Description |
|------------|--------|-------------|
| < N × 0.7 | Normal | System has spare capacity |
| N × 0.7 to N | Busy | System is fully utilized but responsive |
| N to N × 1.5 | Overloaded | System may experience slowdowns |
| > N × 1.5 | Critical | Processes are waiting for CPU time |

### Example (8-core system)

| Load | Status | Color |
|------|--------|-------|
| 2.5 | Normal | OK (green) |
| 5.6 | Busy | Warning (yellow) |
| 8.0 | Fully loaded | Warning (yellow) |
| 12.0 | Overloaded | Error (red) |

## Display Format

| Option | Output | Example |
|--------|--------|---------|
| `show_cores = true` | `load/cores` | `2.5/8` |
| `show_cores = false` | `load` | `2.5` |

## Platform-Specific Behavior

### macOS

Uses `sysctl -n vm.loadavg` for load average and `sysctl -n hw.ncpu` for core count.

```bash
# Check load average
sysctl -n vm.loadavg

# Check CPU count
sysctl -n hw.ncpu
```

### Linux

Uses `/proc/loadavg` for load average and `nproc` or `/proc/cpuinfo` for core count.

```bash
# Check load average
cat /proc/loadavg

# Check CPU count
nproc
```

## Troubleshooting

### Load Average Not Showing

1. Verify system commands are available:
   ```bash
   # macOS
   sysctl -n vm.loadavg
   sysctl -n hw.ncpu

   # Linux
   cat /proc/loadavg
   nproc
   ```

2. Check if plugin is enabled:
   ```bash
   tmux show-options -g | grep powerkit_plugins
   ```

3. Test plugin directly:
   ```bash
   POWERKIT_ROOT="/path/to/tmux-powerkit" ./bin/powerkit-plugin loadavg
   ```

### Incorrect Core Count

If the core count seems wrong:

```bash
# macOS: Check physical vs logical cores
sysctl -n hw.ncpu          # Logical cores (with hyperthreading)
sysctl -n hw.physicalcpu   # Physical cores

# Linux: Check core count
nproc                      # All cores
nproc --all               # Including offline cores
lscpu | grep "^CPU(s):"   # Detailed info
```

The plugin uses logical core count (including hyperthreading) as this matches the system's scheduling capacity.

### Thresholds Not Triggering

If colors don't change when load is high:

1. Verify threshold calculations:
   ```bash
   # For 8-core system with defaults:
   # Warning: 8 × 0.7 = 5.6
   # Critical: 8 × 1.0 = 8.0
   ```

2. Check current health level:
   ```bash
   POWERKIT_ROOT="/path/to/tmux-powerkit" ./bin/powerkit-plugin loadavg
   # Look for health in output
   ```

3. Adjust multipliers if needed:
   ```bash
   set -g @powerkit_plugin_loadavg_warning_multiplier "0.6"
   set -g @powerkit_plugin_loadavg_critical_multiplier "0.9"
   ```

## Comparison with CPU Plugin

| Metric | loadavg | cpu |
|--------|---------|-----|
| What it shows | Average number of processes waiting | Instant CPU usage percentage |
| Time scale | 1/5/15 minute average | Current snapshot |
| Best for | Long-term trends, system saturation | Instant utilization, burst detection |
| Value range | 0 to infinity | 0% to 100% |
| Updates | Smoothed over time | Immediate |

Use both plugins together for comprehensive CPU monitoring:
```bash
set -g @powerkit_plugins "cpu,loadavg"
```

## Related Plugins

- [PluginCpu](PluginCpu) - Display instant CPU usage percentage
- [PluginUptime](PluginUptime) - Display system uptime
- [PluginMemory](PluginMemory) - Display memory usage
