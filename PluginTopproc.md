# Plugin: topproc

Display the process consuming the most CPU.

## Screenshot

```
 node 87.5%      # OK - green
 compile 92.3%   # Error - red
 (hidden)        # When ps fails
```

## Requirements

| Property | Value |
|----------|-------|
| **Platform** | macOS, Linux (POSIX ps) |
| **Dependencies** | `ps` (built-in) |
| **Content Type** | dynamic |
| **Presence** | conditional |

## Quick Start

```bash
set -g @powerkit_plugins "topproc"
```

## Configuration Example

```bash
# Enable plugin
set -g @powerkit_plugins "topproc"

# Thresholds (higher = worse)
set -g @powerkit_plugin_topproc_warning_threshold "70"
set -g @powerkit_plugin_topproc_critical_threshold "90"

# Display options
set -g @powerkit_plugin_topproc_icon ""
set -g @powerkit_plugin_topproc_max_length "15"

# Cache duration (seconds)
set -g @powerkit_plugin_topproc_cache_ttl "5"

# Only show when above threshold
set -g @powerkit_plugin_topproc_show_only_on_threshold "false"
```

## Options Reference

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_plugin_topproc_icon` | icon | `` | Plugin icon |
| `@powerkit_plugin_topproc_warning_threshold` | number | `70` | Warning threshold (%) |
| `@powerkit_plugin_topproc_critical_threshold` | number | `90` | Critical threshold (%) |
| `@powerkit_plugin_topproc_max_length` | number | `15` | Max process name length |
| `@powerkit_plugin_topproc_cache_ttl` | number | `5` | Cache duration in seconds |
| `@powerkit_plugin_topproc_show_only_on_threshold` | bool | `false` | Only show when above warning |

## States

| State | Condition | Visibility |
|-------|-----------|------------|
| `active` | Process data available | Visible |
| `inactive` | `ps` command fails | Hidden |

## Health Levels

| Level | Condition | Color |
|-------|-----------|-------|
| `ok` | Below warning threshold (< 70%) | Green |
| `warning` | Between warning and critical (70-90%) | Yellow |
| `error` | Above critical threshold (> 90%) | Red |

## macOS Path Handling

On macOS, `ps` returns full executable paths (e.g., `/Applications/Chrome.app/Contents/MacOS/Chrome`). The plugin automatically extracts the basename for display.

## Examples

### Minimal Configuration

```bash
set -g @powerkit_plugins "topproc"
```

### Hide Until High CPU

```bash
set -g @powerkit_plugins "topproc"
set -g @powerkit_plugin_topproc_show_only_on_threshold "true"
set -g @powerkit_plugin_topproc_warning_threshold "50"
```

### Lower Thresholds for Servers

```bash
set -g @powerkit_plugins "topproc"
set -g @powerkit_plugin_topproc_warning_threshold "30"
set -g @powerkit_plugin_topproc_critical_threshold "50"
```

## Troubleshooting

### Always Shows 0%

- Check if `ps` command is available
- Verify `ps -eo pid,pcpu,comm` works on your system
- Some minimal containers lack `ps`

### Plugin Hidden

- `ps` command may have failed
- Check if `procps` is installed on Linux
- Run `ps aux` manually to verify

### Weird Process Names

- On macOS, full paths are shown by `ps`
- Plugin extracts basename automatically
- Use `max_length` to truncate long names

## Related Plugins

- [PluginCpu](PluginCpu) - Overall CPU usage percentage
- [PluginMemory](PluginMemory) - Memory usage monitoring
- [PluginLoadavg](PluginLoadavg) - System load average
