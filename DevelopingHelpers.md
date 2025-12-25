# Developing Helpers

Guide to creating interactive helper components.

## Helper Structure

Create a file in `src/helpers/<name>.sh`:

```bash
#!/usr/bin/env bash
# Helper: <name>
# Description: <brief description>

POWERKIT_ROOT="${POWERKIT_ROOT:-$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)}"
. "${POWERKIT_ROOT}/src/contract/helper_contract.sh"

helper_main() {
    local action="${1:-default}"
    # Implementation
}

helper_dispatch "<name>" "$@"
```

## UI Functions

### Selection Menu

```bash
# Filter list with fzf
selected=$(helper_filter "Select item:" "$items")

# Choose from options
selected=$(helper_choose "Choose:" "Option 1" "Option 2" "Option 3")

# Multi-select
selected=$(helper_multi_select "Select items:" "$items")
```

### Confirmation

```bash
if helper_confirm "Delete file?"; then
    rm "$file"
fi
```

### Input

```bash
# Text input
name=$(helper_input "Enter name:")

# Hidden input (password)
pass=$(helper_password "Enter password:")
```

### Display

```bash
# Toast notification (styles: simple, warning, error, success)
toast "Operation complete!" "success"

# Popup window
helper_popup "Title" "Content to display"

# Pager for long content
helper_pager "Log Output" "$log_content"
```

### Clipboard

```bash
# Copy to clipboard
helper_copy "$value"

# Copy and notify
helper_copy_notify "$value" "Copied!"
```

## Complete Example

```bash
#!/usr/bin/env bash
# Helper: theme_selector
# Description: Interactive theme selection

POWERKIT_ROOT="${POWERKIT_ROOT:-$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)}"
. "${POWERKIT_ROOT}/src/contract/helper_contract.sh"

_get_themes() {
    local theme_dir="$POWERKIT_ROOT/src/themes"
    for theme in "$theme_dir"/*/; do
        [[ -d "$theme" ]] || continue
        basename "$theme"
    done
}

_get_variants() {
    local theme="$1"
    local theme_dir="$POWERKIT_ROOT/src/themes/$theme"
    for variant in "$theme_dir"/*.sh; do
        [[ -f "$variant" ]] || continue
        basename "$variant" .sh
    done
}

_apply_theme() {
    local theme="$1"
    local variant="$2"

    tmux set-option -g @powerkit_theme "$theme"
    tmux set-option -g @powerkit_theme_variant "$variant"

    # Trigger reload
    tmux refresh-client -S

    toast "Theme: $theme/$variant" "success"
}

_do_select() {
    local themes theme variants variant

    # Select theme
    themes=$(_get_themes)
    theme=$(helper_filter "Select theme:" "$themes")
    [[ -z "$theme" ]] && return 1

    # Select variant
    variants=$(_get_variants "$theme")
    variant=$(helper_filter "Select variant:" "$variants")
    [[ -z "$variant" ]] && return 1

    _apply_theme "$theme" "$variant"
}

_do_preview() {
    local themes
    themes=$(_get_themes)
    helper_pager "Available Themes" "$themes"
}

helper_main() {
    local action="${1:-select}"

    case "$action" in
        select) _do_select ;;
        preview) _do_preview ;;
        *) _do_select ;;
    esac
}

helper_dispatch "theme_selector" "$@"
```

## Triggering Helpers

### Via Keybinding

```bash
# In plugin's plugin_setup_keybindings()
tmux bind-key "C-t" run-shell "${POWERKIT_ROOT}/src/helpers/theme_selector.sh"
```

### Via Command

```bash
# Direct execution
./src/helpers/theme_selector.sh select

# With action
./src/helpers/theme_selector.sh preview
```

## Helper Actions

Use actions to support multiple operations:

```bash
helper_main() {
    case "${1:-default}" in
        select) _do_select ;;
        add) _do_add ;;
        remove) _do_remove ;;
        list) _do_list ;;
        *) _do_default ;;
    esac
}
```

## Error Handling

```bash
_do_action() {
    local result

    result=$(risky_operation 2>&1) || {
        toast "Error: $result" "error"
        return 1
    }

    toast "Success!" "success"
}
```

## Testing

```bash
# Test execution
./src/helpers/my_helper.sh

# Test specific action
./src/helpers/my_helper.sh preview

# Debug mode
POWERKIT_DEBUG=true ./src/helpers/my_helper.sh
```

## Best Practices

1. **Default action**: Always handle missing action
2. **Error feedback**: Use `toast` with "error" style for errors
3. **Cancellation**: Handle empty selection gracefully
4. **Clipboard**: Offer copy option when appropriate
5. **Documentation**: Document available actions

## Related

- [Helper Contract](ContractHelper) - Contract specification
- [Keybindings](Keybindings) - Trigger via keys
- [Helpers](Helpers) - Available helpers
