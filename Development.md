# Development Guide

This guide covers the architecture, design patterns, and best practices for developing PowerKit plugins and contributing to the project.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Plugin Interface Contract](#plugin-interface-contract)
- [Creating a New Plugin](#creating-a-new-plugin)
- [Code Style Guidelines](#code-style-guidelines)
- [Error Handling Patterns](#error-handling-patterns)
- [Testing](#testing)
- [Performance Considerations](#performance-considerations)

---

## Architecture Overview

### Core Components

```
src/
├── source_guard.sh      # Prevents multiple sourcing
├── defaults.sh          # All default values (DRY)
├── utils.sh             # Utility functions
├── cache.sh             # Caching system
├── plugin_bootstrap.sh  # Plugin initialization
├── plugin_helpers.sh    # Plugin helper functions
├── render_plugins.sh    # Plugin rendering engine
├── plugin/              # Individual plugins
└── themes/              # Theme definitions
```

### Module Loading Order

Modules must be loaded in this specific order to ensure proper initialization:

1. `source_guard.sh` - Must be first (provides source guards)
2. `defaults.sh` - Configuration defaults
3. `utils.sh` - Utility functions
4. `cache.sh` - Caching system

The `plugin_bootstrap.sh` handles this automatically for plugins.

### Source Guard Pattern

All modules use source guards to prevent multiple sourcing:

```bash
# At the top of every module
source_guard "module_name" && return 0
```

---

## Plugin Interface Contract

Every plugin **MUST** implement these functions:

### Required Functions

```bash
# Returns the plugin type
# Types: static | dynamic | conditional
plugin_get_type() {
    printf 'static'  # or 'dynamic' or 'conditional'
}

# Returns the plugin content to display
load_plugin() {
    printf 'Hello World'
}
```

### Optional Functions

```bash
# Declare external dependencies (contract)
# Use require_cmd for dependencies, NOT for runtime logic
plugin_check_dependencies() {
    require_cmd "curl" || return 1      # Required
    require_cmd "jq" 1                  # Optional (1 = won't fail)
    require_any_cmd "foo" "bar" || return 1  # Need at least one
    return 0
}

# Returns display configuration
# Format: "visible:accent:accent_icon:icon"
# - visible: 1 (show) or 0 (hide)
# - accent: semantic color name for content background
# - accent_icon: semantic color name for icon background
# - icon: custom icon character
plugin_get_display_info() {
    default_plugin_display_info "${1:-}"  # Use helper for simple cases
}

# Setup interactive keybindings
setup_keybindings() {
    local key=$(get_tmux_option "@powerkit_plugin_myplugin_key" "M")
    tmux bind-key "$key" run-shell "..."
}
```

### Plugin Types

| Type | Description | Threshold Colors | Visibility |
|------|-------------|------------------|------------|
| `static` | Always visible, informational data | No automatic | Always shown |
| `dynamic` | System metrics, automatic thresholds | Yes (if empty colors) | Always shown |
| `conditional` | Context-dependent, can hide | No automatic | Based on content |

---

## Creating a New Plugin

### Step 1: Create the Plugin File

```bash
#!/usr/bin/env bash
# Plugin: myplugin - Brief description

ROOT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
. "$ROOT_DIR/../plugin_bootstrap.sh"

plugin_init "myplugin"

# Dependency contract (optional but recommended)
plugin_check_dependencies() {
    require_cmd "curl" || return 1  # Required
    require_cmd "jq" 1              # Optional
    return 0
}

plugin_get_type() { printf 'static'; }

plugin_get_display_info() { default_plugin_display_info "${1:-}"; }

_compute_myplugin() {
    # Use has_cmd for runtime logic (NOT require_cmd)
    if has_cmd jq; then
        curl -s api.example.com | jq -r '.value'
    else
        curl -s api.example.com
    fi
}

load_plugin() {
    cache_get_or_compute "$CACHE_KEY" "$CACHE_TTL" _compute_myplugin
}

[[ "${BASH_SOURCE[0]}" == "${0}" ]] && load_plugin || true
```

### Step 2: Add Defaults

In `src/defaults.sh`:

```bash
# MyPlugin defaults
POWERKIT_PLUGIN_MYPLUGIN_ICON=""
POWERKIT_PLUGIN_MYPLUGIN_ACCENT_COLOR="$_DEFAULT_ACCENT"
POWERKIT_PLUGIN_MYPLUGIN_ACCENT_COLOR_ICON="$_DEFAULT_ACCENT_ICON"
POWERKIT_PLUGIN_MYPLUGIN_CACHE_TTL="30"
```

### Step 3: Create Documentation

Create `wiki/MyPlugin.md` with:

- Description
- Requirements/Dependencies
- Configuration options
- Examples

### Step 4: Add Tests

Update `tests/test_plugins.sh` or create specific tests.

---

## Code Style Guidelines

### Variable Naming

```bash
# Plugin names
plugin_name          # Raw name
plugin_name_upper    # Uppercase with underscores

# Colors (use descriptive suffixes)
accent               # Background color value
accent_icon          # Icon background color value
accent_strong        # Emphasized version

# Boolean/state
is_critical          # Clear yes/no intent
cache_hit            # State indicator
has_threshold        # Feature flag
```

### Function Naming

```bash
# Public functions: verb-noun pattern
get_file_mtime()
apply_threshold_colors()

# Private/internal: prefix with underscore
_process_external_plugin()
_string_hash()

# Predicates: is_ or has_ prefix
is_macos()
has_threshold()
```

### Indentation

- Use 4 spaces (no tabs)
- Align continuation lines

---

## Error Handling Patterns

### Standardized Patterns

```bash
# 1. Silent failure with fallback value
size=$(stat -f%z "$file" 2>/dev/null || echo 0)

# 2. Commands that shouldn't fail the script
tmux display-message "Message" 2>/dev/null || true

# 3. Silent command existence check
command -v apt &>/dev/null && echo "apt available"

# 4. Function with error return
validate_file() {
    [[ ! -f "$file" ]] && { log_error "source" "File not found"; return 1; }
}

# 5. Named constants with fallbacks
timeout="${_DEFAULT_TIMEOUT_SHORT:-5}"
```

### Guidelines

- Use `2>/dev/null` for expected errors
- Use `&>/dev/null` only for existence checks
- Always provide fallback values
- Log errors before returning

---

## Testing

### Running Tests

```bash
# Test all plugins
./tests/test_plugins.sh

# Test specific plugin
./tests/test_plugins.sh cpu

# Run shellcheck
shellcheck src/**/*.sh
```

### Test Types

| Type | Description |
|------|-------------|
| syntax | Bash syntax validation (`bash -n`) |
| source | File can be sourced without errors |
| functions | Required functions exist |
| display_info | Output format validation |
| caching | Cache functions work correctly |
| shellcheck | Static analysis |

### Adding Behavior Tests

```bash
# Example: Test output format
test_cpu_output_format() {
    local output=$(./src/plugin/cpu.sh)
    [[ "$output" =~ ^[[:space:]]*[0-9]+%$ ]] && log_pass "cpu: output format valid"
}
```

---

## Performance Considerations

### Caching Best Practices

```bash
# Always use cache_get_or_compute
load_plugin() {
    cache_get_or_compute "$CACHE_KEY" "$CACHE_TTL" _compute_function
}

# Set appropriate TTL based on data volatility
# - System metrics (CPU, memory): 2-5 seconds
# - Network operations: 30-300 seconds
# - Static info (hostname): 3600 seconds
```

### Avoid Forks

```bash
# BAD: Forking to grep
result=$(echo "$string" | grep -o '[0-9]+')

# GOOD: Use bash regex
[[ "$string" =~ ([0-9]+) ]] && result="${BASH_REMATCH[1]}"
```

### Use Batch Operations

```bash
# BAD: Multiple tmux calls
val1=$(tmux show-option -gv @opt1)
val2=$(tmux show-option -gv @opt2)

# GOOD: Use _batch_load_tmux_options (loaded automatically)
# Options are cached after first call
val1=$(get_tmux_option "@opt1" "default")
val2=$(get_tmux_option "@opt2" "default")
```

### Avoid Subshells When Possible

```bash
# BAD: Subshell for cd
(
    cd "$path"
    git status
)

# GOOD: Use git -C or absolute paths
git -C "$path" status
```

---

## Helper Functions Reference

### From `plugin_helpers.sh`

| Function | Description |
|----------|-------------|
| `plugin_init(name)` | Initialize plugin with cache settings |
| `get_plugin_option(opt, default)` | Get plugin-specific tmux option |
| **Dependency Contract (use ONLY in `plugin_check_dependencies()`):** | |
| `require_cmd(cmd, optional)` | Declare dependency (optional=1 for non-required) |
| `require_any_cmd(cmd1, cmd2, ...)` | Declare alternative dependencies |
| **Runtime Command Check (use in plugin logic):** | |
| `has_cmd(cmd)` | Check if command exists (no side effects) |
| **Other Helpers:** | |
| `default_plugin_display_info(content)` | Default display info implementation |
| `apply_threshold_colors(value, plugin, invert)` | Apply warning/critical colors |
| `safe_curl(url, timeout, args...)` | Safe curl with error handling |
| `validate_range(value, min, max, default)` | Validate numeric range |
| `validate_bool(value, default)` | Validate boolean value |
| `detect_audio_backend()` | Detect audio system (macos/pipewire/pulse/alsa) |

### From `utils.sh`

| Function | Description |
|----------|-------------|
| `get_tmux_option(option, default)` | Get tmux option with fallback |
| `get_powerkit_color(semantic_name)` | Resolve semantic color to hex |
| `is_macos()` / `is_linux()` / `is_wsl()` | Platform detection |
| `extract_numeric(string)` | Extract first number from string |
| `build_display_info(show, accent, icon, icon_char)` | Build display info string |
| `log_debug/info/warn/error(source, msg)` | Logging functions |

### From `cache.sh`

| Function | Description |
|----------|-------------|
| `cache_get(key, ttl)` | Get cached value if valid |
| `cache_set(key, value)` | Store value in cache |
| `cache_get_or_compute(key, ttl, cmd...)` | Get cached or compute new value |
| `cache_invalidate(key)` | Remove cached value |
| `cache_age(key)` | Get cache age in seconds |

---

## Semantic Color Names

Use semantic names instead of hex colors for theme compatibility:

| Name | Usage |
|------|-------|
| `primary` | Main accent color |
| `secondary` | Default plugin background |
| `accent` | Highlighted elements |
| `success` | Positive states |
| `warning` | Warning states |
| `error` | Error/critical states |
| `info` | Informational elements |
| `active` | Active/selected state |

Variants: Add `-strong` or `-subtle` suffix (e.g., `warning-strong`).

---

## Commit Guidelines

Follow conventional commits:

```
feat(plugin): add new crypto plugin
fix(battery): correct WSL detection
refactor(cache): simplify get_or_compute
docs(wiki): add development guide
chore(deps): update shellcheck version
```

---

## Need Help?

- Check existing plugins for examples
- Read the [CLAUDE.md](../CLAUDE.md) for detailed architecture
- Open an issue on GitHub for questions
