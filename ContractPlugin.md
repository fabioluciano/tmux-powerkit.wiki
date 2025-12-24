# Plugin Contract

The Plugin Contract defines how plugins provide data and semantics for the status bar.

## Overview

Plugins are responsible for collecting data and reporting semantic meaning. They do NOT make visual decisions. The renderer determines colors, formatting, and presentation based on plugin-reported state and health.

## Purpose

Separate data collection from visual presentation, enabling:
- Theme changes without plugin modifications
- Consistent visual behavior across plugins
- Clear boundaries of responsibility

## Responsibilities

Plugins MUST:
- Collect data using `plugin_data_set()`
- Report state: `inactive|active|degraded|failed`
- Report health: `ok|info|warning|error`
- Return plain text in `plugin_render()`
- Return appropriate icon in `plugin_get_icon()`

Plugins MUST NOT:
- Decide colors or use color options
- Apply tmux formatting codes
- Build segments
- Access other plugins' data

## Required Functions

| Function | Returns | Description |
|----------|---------|-------------|
| `plugin_collect()` | void | Collect data, store via `plugin_data_set()` |
| `plugin_get_content_type()` | `static\|dynamic` | Content update frequency |
| `plugin_get_presence()` | `always\|conditional` | When plugin is visible |
| `plugin_get_state()` | `inactive\|active\|degraded\|failed` | Plugin operational state |
| `plugin_get_health()` | `ok\|info\|warning\|error` | Data health level |
| `plugin_render()` | string | Plain text content (NO formatting) |
| `plugin_get_icon()` | string | Icon character |

## Optional Functions

| Function | Returns | Description |
|----------|---------|-------------|
| `plugin_get_metadata()` | void | Set metadata via `metadata_set()` |
| `plugin_check_dependencies()` | 0\|1 | Check required commands |
| `plugin_declare_options()` | void | Declare configurable options |
| `plugin_get_context()` | string | Additional context (e.g., "charging") |
| `plugin_setup_keybindings()` | void | Register keybindings |

## Valid Values

### State

| Value | Description |
|-------|-------------|
| `inactive` | Plugin has no data or is disabled |
| `active` | Plugin is working normally |
| `degraded` | Plugin working with reduced functionality |
| `failed` | Plugin encountered an error |

### Health

| Value | Description |
|-------|-------------|
| `ok` | Normal, healthy state |
| `info` | Informational, attention-worthy |
| `warning` | Approaching threshold, needs attention |
| `error` | Critical, threshold exceeded |

### Content Type

| Value | Description |
|-------|-------------|
| `static` | Content rarely changes (hostname, uptime) |
| `dynamic` | Content changes frequently (cpu, memory) |

### Presence

| Value | Description |
|-------|-------------|
| `always` | Always visible in status bar |
| `conditional` | Hidden when inactive |

## Example Implementation

```bash
#!/usr/bin/env bash
# Plugin: example

. "${POWERKIT_ROOT}/src/contract/plugin_contract.sh"

plugin_check_dependencies() {
    require_cmd "some_command" || return 1
    return 0
}

plugin_declare_options() {
    declare_option "warning_threshold" "number" "70" "Warning threshold"
    declare_option "critical_threshold" "number" "90" "Critical threshold"
    declare_option "icon" "icon" $'\uf0e7' "Default icon"
}

plugin_collect() {
    local value
    value=$(some_command 2>/dev/null)
    plugin_data_set "value" "$value"
}

plugin_get_content_type() { printf 'dynamic'; }
plugin_get_presence() { printf 'conditional'; }

plugin_get_state() {
    local value
    value=$(plugin_data_get "value")
    [[ -n "$value" ]] && printf 'active' || printf 'inactive'
}

plugin_get_health() {
    local value warn crit
    value=$(plugin_data_get "value")
    warn=$(get_option "warning_threshold")
    crit=$(get_option "critical_threshold")

    if (( value >= crit )); then
        printf 'error'
    elif (( value >= warn )); then
        printf 'warning'
    else
        printf 'ok'
    fi
}

plugin_render() {
    local value
    value=$(plugin_data_get "value")
    printf '%s%%' "${value:-0}"
}

plugin_get_icon() {
    printf '%s' "$(get_option 'icon')"
}

plugin_init "example"
```

## Related

- [Architecture](Architecture) - System overview
- [Developing Plugins](DevelopingPlugins) - Step-by-step guide
- [Theme Contract](ContractTheme) - Color definitions
