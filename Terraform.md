# Terraform Plugin

Display Terraform/OpenTofu workspace with production warnings.

## Overview

The Terraform plugin shows the current workspace when in a directory containing `.tf` files, with visual warnings for production environments.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `terraform` or `tofu` | At least one | Terraform or OpenTofu CLI (either one is sufficient) |

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_terraform_icon` | `` | Terraform icon |
| `@powerkit_plugin_terraform_icon_tofu` | `` | OpenTofu icon |
| `@powerkit_plugin_terraform_tool` | `terraform` | Preferred tool: `terraform` or `tofu` |
| `@powerkit_plugin_terraform_show_only_in_dir` | `true` | Only show in TF directories |
| `@powerkit_plugin_terraform_show_pending` | `true` | Show `*` when plan file exists |
| `@powerkit_plugin_terraform_warn_on_prod` | `true` | Highlight production workspaces |
| `@powerkit_plugin_terraform_prod_keywords` | `prod,production,prd` | Keywords that indicate production |
| `@powerkit_plugin_terraform_workspace_key` | `C-f` | Keybinding to open workspace selector |
| `@powerkit_plugin_terraform_cache_ttl` | `30` | Cache duration in seconds |
| `@powerkit_plugin_terraform_prod_accent_color` | `error` | Production workspace color |
| `@powerkit_plugin_terraform_pending_accent_color` | `warning` | Pending changes color |

## Interactive Workspace Selector

The plugin provides an interactive menu to switch Terraform/OpenTofu workspaces directly from tmux.

### Setting Up the Keybinding

```bash
# Bind prefix + Ctrl-f to open workspace selector
set -g @powerkit_plugin_terraform_workspace_key "C-f"
```

### Features

- **List workspaces**: Shows all available workspaces with current one marked (●)
- **Switch workspace**: Select a workspace to switch instantly
- **Create new workspace**: Option to create a new workspace from the menu
- **Auto-refresh**: Cache is automatically cleared when switching, updating the status bar immediately

### Menu Preview

```
┌─────────────────────────┐
│   Select Workspace     │
├─────────────────────────┤
│ ● dev                   │
│   staging               │
│   production            │
│                         │
│ + New workspace...      │
└─────────────────────────┘
```

### Prerequisites

The interactive workspace selector keybinding is only set up when either `terraform` or `tofu` (OpenTofu) is installed and available in PATH. If neither tool is installed, the keybinding will not be registered, even if configured in your tmux.conf.

## Display States

| State | Indicator | Color |
|-------|-----------|-------|
| Normal workspace | `dev` | Default |
| Production workspace | `production` | Error (red) |
| Pending changes | `dev*` | Warning (yellow) |

## Usage Examples

### Basic Usage

```bash
# Auto-detects .tf files - nothing needed
```

### OpenTofu Preference

```bash
set -g @powerkit_plugin_terraform_tool "tofu"
```

### Custom Production Keywords

```bash
set -g @powerkit_plugin_terraform_prod_keywords "prod,production,live,main"
```

## Notes

- Works with both Terraform and OpenTofu
- Production detection is case-insensitive
- Shows `*` when tfplan file exists
