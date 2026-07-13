# Plugin: appearance

Display and synchronize macOS light or dark appearance with the configured PowerKit theme.

## Requirements

| Property | Value |
|----------|-------|
| **Platform** | macOS |
| **Dependencies** | `defaults` |
| **Content Type** | dynamic |
| **Presence** | conditional |

## Quick Start

```bash
set -g @powerkit_plugins "appearance"
```

The plugin is hidden on unsupported platforms. See the option viewer in tmux for the available appearance and theme options.
