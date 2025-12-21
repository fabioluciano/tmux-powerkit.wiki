# Helper Development Guide

This guide covers the architecture, design patterns, and best practices for creating PowerKit helpers. Helpers are standalone scripts that provide interactive functionality for plugins, such as selectors, popups, and menus.

## Table of Contents

- [What are Helpers?](#what-are-helpers)
- [Helper Contract](#helper-contract)
- [Creating a New Helper](#creating-a-new-helper)
- [Helper Bootstrap](#helper-bootstrap)
- [Best Practices](#best-practices)
- [Common Patterns](#common-patterns)
- [Available Utilities](#available-utilities)
- [Testing Helpers](#testing-helpers)

---

## What are Helpers?

Helpers are standalone bash scripts located in `src/helpers/` that provide interactive functionality for plugins. Unlike plugins (which output text for the status bar), helpers:

- Are invoked via keybindings or tmux commands
- Provide interactive UI elements (popups, menus, selectors)
- Can modify system state (switch audio devices, unlock vaults, etc.)
- Run independently of the status bar rendering cycle

### Examples of Helpers

| Helper | Plugin | Description |
|--------|--------|-------------|
| `audio_device_selector.sh` | audiodevices | Select input/output audio devices |
| `bitwarden_password_selector.sh` | bitwarden | Search and copy passwords |
| `kubernetes_selector.sh` | kubernetes | Switch contexts/namespaces |
| `theme_selector.sh` | core | Change themes interactively |
| `pomodoro_timer.sh` | pomodoro | Control pomodoro timer |
| `jira_issue_selector.sh` | jira | Browse and copy Jira issues |

---

## Helper Contract

While helpers are more flexible than plugins, they should follow these conventions:

### Required Structure

```bash
#!/usr/bin/env bash
# Helper: helper_name - Brief description of what it does

set -euo pipefail

CURRENT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ROOT_DIR="$CURRENT_DIR/.."

# Source common dependencies
# shellcheck source=src/helper_bootstrap.sh
. "$ROOT_DIR/helper_bootstrap.sh"

# =============================================================================
# Constants (optional)
# =============================================================================

CACHE_FILE="$POWERKIT_CACHE_DIR/myhelper.cache"
CACHE_TTL=300

# =============================================================================
# Main Functions
# =============================================================================

my_main_function() {
    # Implementation
}

# =============================================================================
# Entry Point
# =============================================================================

case "${1:-}" in
    action1) my_action1 ;;
    action2) my_action2 ;;
    *)       echo "Usage: $0 {action1|action2}"; exit 1 ;;
esac
```

### Contract Requirements

| Requirement | Description |
|-------------|-------------|
| Shebang | Must use `#!/usr/bin/env bash` |
| Strict mode | Must use `set -euo pipefail` |
| Bootstrap | Must source `helper_bootstrap.sh` |
| Entry point | Must have a `case` statement for subcommands |
| Documentation | Must have a header comment describing the helper |

---

## Creating a New Helper

### Step 1: Create the Helper File

```bash
# src/helpers/my_selector.sh
#!/usr/bin/env bash
# Helper: my_selector - Interactive selector for my feature

set -euo pipefail

CURRENT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ROOT_DIR="$CURRENT_DIR/.."

# shellcheck source=src/helper_bootstrap.sh
. "$ROOT_DIR/helper_bootstrap.sh"

# =============================================================================
# Configuration
# =============================================================================

MY_CACHE="$POWERKIT_CACHE_DIR/my_feature.cache"

# =============================================================================
# Core Functions
# =============================================================================

show_selector() {
    # Check dependencies
    command -v fzf &>/dev/null || { toast "fzf required" "simple"; return 0; }

    # Get items
    local items
    items=$(get_my_items)
    [[ -z "$items" ]] && { toast "No items found" "simple"; return 0; }

    # Show selector
    local selected
    selected=$(echo "$items" | fzf --prompt=" " --height=100% --layout=reverse) || true

    [[ -z "$selected" ]] && return 0

    # Handle selection
    handle_selection "$selected"
}

get_my_items() {
    # Return items, one per line
    echo "item1"
    echo "item2"
    echo "item3"
}

handle_selection() {
    local item="$1"
    toast "Selected: $item" "simple"
}

# =============================================================================
# Entry Point
# =============================================================================

case "${1:-select}" in
    select)  show_selector ;;
    refresh) refresh_cache ;;
    *)       echo "Usage: $0 {select|refresh}"; exit 1 ;;
esac
```

### Step 2: Register the Keybinding in the Plugin

In your plugin's `setup_keybindings()` function:

```bash
setup_keybindings() {
    local helper="$ROOT_DIR/helpers/my_selector.sh"
    local key=$(get_option "selector_key")
    local width=$(get_option "selector_width")
    local height=$(get_option "selector_height")

    [[ -n "$key" ]] && tmux bind-key "$key" display-popup \
        -E -w "$width" -h "$height" "bash '$helper' select"
}
```

### Step 3: Add Documentation

Create `wiki/MyPlugin.md` or update existing documentation to include:

- Keybinding description
- Dependencies (fzf, curl, etc.)
- Usage examples

---

## Helper Bootstrap

The `helper_bootstrap.sh` file provides all common utilities:

```bash
# What helper_bootstrap.sh loads:
├── defaults.sh      # All POWERKIT_* configuration defaults
├── utils.sh         # Utility functions (logging, tmux options, colors)
├── cache.sh         # Caching functions
└── plugin_helpers.sh # Helper utilities (toast, clipboard, etc.)

# What it exports:
$POWERKIT_CACHE_DIR  # ~/.cache/tmux-powerkit (directory created automatically)
```

### Available After Bootstrap

```bash
# From utils.sh
is_macos              # Platform detection
is_linux
get_tmux_option       # Get tmux options with defaults
get_powerkit_color    # Resolve semantic colors
log_debug/info/warn/error  # Logging

# From cache.sh
cache_get             # Get cached value
cache_set             # Store cached value
cache_get_or_compute  # Get or compute cached value

# From plugin_helpers.sh
toast                 # Show tmux display-message
copy_to_clipboard     # Copy text to clipboard
has_cmd               # Check if command exists
safe_curl             # Safe HTTP request
```

---

## Best Practices

### 1. Always Check Dependencies

```bash
show_selector() {
    # Required tool
    command -v fzf &>/dev/null || {
        toast "fzf required: brew install fzf" "simple"
        return 0
    }

    # Optional tool with fallback
    if command -v jq &>/dev/null; then
        parse_with_jq
    else
        parse_with_awk
    fi
}
```

### 2. Use Toast for Feedback

```bash
# Simple toast (uses tmux display-message)
toast "Message here" "simple"

# Toast with icon
toast " Action completed" "simple"

# Error toast
toast " Something went wrong" "simple"
```

### 3. Handle Empty Results Gracefully

```bash
local items
items=$(get_items)

# Don't show empty selector
[[ -z "$items" ]] && { toast "No items found" "simple"; return 0; }

# Continue with items...
```

### 4. Use Consistent Selector Patterns

```bash
# Standard fzf selector pattern
show_selector() {
    local selected
    selected=$(echo "$items" | fzf \
        --prompt=" Search: " \
        --height=100% \
        --layout=reverse \
        --border \
        --header="Enter: select | Esc: cancel" \
        --preview-window=hidden) || true

    [[ -z "$selected" ]] && return 0
    handle_selection "$selected"
}
```

### 5. Cache Expensive Operations

```bash
ITEMS_CACHE="$POWERKIT_CACHE_DIR/my_items.cache"
ITEMS_CACHE_TTL=300  # 5 minutes

get_items() {
    # Use cache if valid
    if is_cache_valid "$ITEMS_CACHE" "$ITEMS_CACHE_TTL"; then
        cat "$ITEMS_CACHE"
        return
    fi

    # Fetch fresh data
    local items
    items=$(fetch_from_api)

    # Store in cache
    echo "$items" > "$ITEMS_CACHE"
    echo "$items"
}

is_cache_valid() {
    local cache_file="$1"
    local ttl="$2"
    [[ -f "$cache_file" ]] || return 1
    local age=$(($(date +%s) - $(stat -c %Y "$cache_file" 2>/dev/null || stat -f %m "$cache_file")))
    [[ $age -lt $ttl ]]
}
```

### 6. Support Multiple Subcommands

```bash
# Entry point with clear subcommands
case "${1:-}" in
    select)           show_selector ;;
    refresh|update)   refresh_cache ;;
    clear|clean)      clear_cache ;;
    check)            check_status ;;
    *)                echo "Usage: $0 {select|refresh|clear|check}"; exit 1 ;;
esac
```

---

## Common Patterns

### tmux Menu Pattern

```bash
show_menu() {
    local -a menu_args=()

    # Build menu items
    menu_args+=("Option 1" "" "run-shell \"$0 action1\"")
    menu_args+=("Option 2" "" "run-shell \"$0 action2\"")
    menu_args+=("" "" "")  # Separator
    menu_args+=("Cancel" "" "")

    # Display menu
    tmux display-menu -T " Select Action" -x C -y C "${menu_args[@]}"
}
```

### tmux Popup Pattern

```bash
show_popup() {
    local script_path="${BASH_SOURCE[0]}"
    local width="${1:-60%}"
    local height="${2:-60%}"

    tmux display-popup -E -w "$width" -h "$height" \
        "bash '$script_path' select"
}
```

### Check-Before-Popup Pattern

```bash
# Check state BEFORE opening popup (avoid empty popups)
check_and_select() {
    local popup_width="${1:-60%}"
    local popup_height="${2:-60%}"

    # Check prerequisites
    if ! is_service_available; then
        toast " Service not available" "simple"
        return 0
    fi

    # Open popup only if prerequisites met
    local script_path="${BASH_SOURCE[0]}"
    tmux display-popup -E -w "$popup_width" -h "$popup_height" \
        "bash '$script_path' select"
}
```

### API Authentication Pattern

```bash
make_authenticated_request() {
    local url="$1"
    local token
    token=$(get_tmux_option "@powerkit_plugin_myservice_token" "")

    [[ -z "$token" ]] && {
        toast " Token not configured" "simple"
        return 1
    }

    safe_curl "$url" 10 -H "Authorization: Bearer $token"
}
```

### Clipboard Pattern

```bash
copy_to_clipboard() {
    local text="$1"

    if is_macos; then
        printf '%s' "$text" | pbcopy
    elif command -v xclip &>/dev/null; then
        printf '%s' "$text" | xclip -selection clipboard
    elif command -v xsel &>/dev/null; then
        printf '%s' "$text" | xsel --clipboard --input
    elif command -v wl-copy &>/dev/null; then
        printf '%s' "$text" | wl-copy
    else
        return 1
    fi
}
```

---

## Available Utilities

### From `plugin_helpers.sh`

| Function | Description |
|----------|-------------|
| `toast(msg, type)` | Show tmux notification |
| `copy_to_clipboard(text)` | Copy to system clipboard |
| `has_cmd(cmd)` | Check if command exists |
| `safe_curl(url, timeout, args)` | Safe HTTP request |
| `run_with_timeout(secs, cmd)` | Run command with timeout |
| `validate_range(val, min, max, default)` | Validate numeric range |
| `validate_bool(val, default)` | Validate boolean |

### From `utils.sh`

| Function | Description |
|----------|-------------|
| `is_macos()` / `is_linux()` | Platform detection |
| `get_tmux_option(opt, default)` | Get tmux option |
| `get_powerkit_color(name)` | Resolve semantic color |
| `log_debug(src, msg)` | Debug logging |
| `log_error(src, msg)` | Error logging |

### From `cache.sh`

| Function | Description |
|----------|-------------|
| `cache_get(key, ttl)` | Get cached value |
| `cache_set(key, value)` | Store cached value |
| `cache_get_or_compute(key, ttl, cmd)` | Get or compute |
| `cache_invalidate(key)` | Remove from cache |

---

## Testing Helpers

### Manual Testing

```bash
# Run directly
./src/helpers/my_selector.sh select

# Test in tmux popup
tmux display-popup -E -w 80% -h 80% "bash ~/.config/tmux/plugins/tmux-powerkit/src/helpers/my_selector.sh select"

# Check syntax
bash -n ./src/helpers/my_selector.sh

# Run shellcheck
shellcheck ./src/helpers/my_selector.sh
```

### Testing Checklist

- [ ] Helper runs without errors
- [ ] Dependencies are checked before use
- [ ] Empty results are handled gracefully
- [ ] Escape/cancel works correctly
- [ ] Toast messages are clear
- [ ] Cache is used where appropriate
- [ ] Works on both macOS and Linux (if applicable)

---

## Helper Examples

### Simple Selector

See `src/helpers/theme_selector.sh` for a simple fzf-based selector.

### Complex Multi-Source Helper

See `src/helpers/bitwarden_password_selector.sh` for a helper that:
- Supports multiple backends (bw, rbw)
- Uses caching
- Has multiple subcommands
- Handles authentication state

### Menu-Based Helper

See `src/helpers/audio_device_selector.sh` for a tmux menu-based helper.

---

## Need Help?

- Check existing helpers in `src/helpers/` for examples
- Read the [Development Guide](Development) for general patterns
- Open an issue on GitHub for questions
