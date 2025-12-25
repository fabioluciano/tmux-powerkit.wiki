# Helper Contract

The Helper Contract defines how helpers provide interactive UI elements.

## Overview

Helpers are interactive components that respond to user input. They can display menus, popups, toasts, or execute commands. Helpers use standardized UI functions for consistent behavior.

## Purpose

Provide consistent interactive experiences:
- Menus for selection
- Popups for information display
- Toasts for notifications
- Commands for actions

## Responsibilities

Helpers MUST:
- Implement `helper_main()` as entry point
- Use provided UI functions for display
- Handle dispatch via `helper_dispatch()`
- Return appropriate exit codes

Helpers MUST NOT:
- Implement UI rendering directly
- Modify plugin data
- Access internal plugin state

## Helper Types

| Type | Description | Display |
|------|-------------|---------|
| `popup` | Interactive popup window | tmux popup |
| `menu` | Selection menu | fzf or similar |
| `command` | Execute action | No display |
| `toast` | Brief notification | tmux message |

## Required Functions

| Function | Description |
|----------|-------------|
| `helper_main()` | Entry point, receives action as argument |

## UI Functions

### Selection

```bash
# Filter list with search
helper_filter "prompt" "item1\nitem2\nitem3"

# Choose from options
helper_choose "prompt" "option1" "option2" "option3"

# Confirm action
helper_confirm "Are you sure?" && do_action
```

### Display

```bash
# Show popup
helper_popup "title" "content"

# Show toast notification (styles: simple, warning, error, success)
toast "Message to display" "simple"

# Show in pager
helper_pager "title" "long content..."
```

### Input

```bash
# Get text input
result=$(helper_input "Enter value:")

# Get password (hidden input)
result=$(helper_password "Enter password:")
```

## Standard Dispatch

```bash
helper_main() {
    local action="${1:-default}"

    case "$action" in
        select) _do_select ;;
        view) _do_view ;;
        *) _do_default ;;
    esac
}

helper_dispatch "helper_name" "$@"
```

## Example Implementation

```bash
#!/usr/bin/env bash
# Helper: example_selector

. "${POWERKIT_ROOT}/src/contract/helper_contract.sh"

_get_items() {
    echo "item1"
    echo "item2"
    echo "item3"
}

_do_select() {
    local items selected
    items=$(_get_items)

    selected=$(helper_filter "Select item:" "$items")
    [[ -z "$selected" ]] && return 1

    toast "Selected: $selected" "success"
    echo "$selected"
}

_do_view() {
    local items
    items=$(_get_items)
    helper_pager "Available Items" "$items"
}

helper_main() {
    local action="${1:-select}"

    case "$action" in
        select) _do_select ;;
        view) _do_view ;;
        *) _do_select ;;
    esac
}

helper_dispatch "example_selector" "$@"
```

## Plugin-Associated Helpers

Some helpers are associated with specific plugins and documented in their plugin pages:

| Helper | Plugin |
|--------|--------|
| `audio_device_selector` | [audiodevices](PluginAudiodevices) |
| `bitwarden_password_selector` | [bitwarden](PluginBitwarden) |
| `bitwarden_totp_selector` | [bitwarden](PluginBitwarden) |
| `jira_issue_selector` | [jira](PluginJira) |
| `pomodoro_timer` | [pomodoro](PluginPomodoro) |
| `terraform_workspace_selector` | [terraform](PluginTerraform) |

## Global Helpers

System-wide helpers not associated with specific plugins are documented in [Helpers](Helpers).

## Related

- [Helpers](Helpers) - Global helpers
- [Developing Helpers](DevelopingHelpers) - Create helpers
- [Keybindings](Keybindings) - Trigger helpers via keybindings
