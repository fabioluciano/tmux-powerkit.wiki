# Git Plugin

Display current git branch with color indication for modified repositories.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `git` | Yes | Git version control system |

## Basic Usage

```bash
set -g @powerkit_plugins 'git'
```

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_git_icon` | `` | Git icon |
| `@powerkit_plugin_git_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_git_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_git_cache_ttl` | `5` | Cache time in seconds |
| `@powerkit_plugin_git_modified_accent_color` | `warning` | Color when repo has changes |
| `@powerkit_plugin_git_modified_accent_color_icon` | `warning-strong` | Icon color when repo has changes |

## Configuration Examples

### Icon

```bash
set -g @powerkit_plugin_git_icon ''
```

### Colors

```bash
# Normal state (clean repository)
set -g @powerkit_plugin_git_accent_color 'secondary'
set -g @powerkit_plugin_git_accent_color_icon 'active'

# Modified state (uncommitted changes)
set -g @powerkit_plugin_git_modified_accent_color 'warning'
set -g @powerkit_plugin_git_modified_accent_color_icon 'warning-strong'
```

### Cache

```bash
# Cache TTL in seconds (default: 5)
set -g @powerkit_plugin_git_cache_ttl '5'
```

## Behavior

The plugin:

1. Detects if the current tmux pane is in a git repository
2. Shows the current branch name
3. Changes color when there are uncommitted changes

**When not in a git repository:** Plugin is hidden (returns empty output)

## Platform Support

| Platform | Support | Notes |
|----------|---------|-------|
| Linux | ✅ | Requires `git` |
| macOS | ✅ | Requires `git` |
| WSL | ✅ | Requires `git` |

## Example Configurations

### Custom Modified Color

```bash
# Make modified repos more visible
set -g @powerkit_plugin_git_modified_accent_color 'error'
set -g @powerkit_plugin_git_modified_accent_color_icon 'error-strong'
```

### Faster Updates

```bash
# Update every 2 seconds
set -g @powerkit_plugin_git_cache_ttl '2'
```

### Custom Icon

```bash
set -g @powerkit_plugin_git_icon ''
```

## All Options

| Option | Default | Description |
|--------|---------|-------------|
| `icon` | `` | Git icon |
| `accent_color` | `secondary` | Clean repo content background |
| `accent_color_icon` | `active` | Clean repo icon background |
| `modified_accent_color` | `warning` | Modified repo content background |
| `modified_accent_color_icon` | `warning-strong` | Modified repo icon background |
| `cache_ttl` | `5` | Cache time in seconds |

## Display States

| State | Color | Description |
|-------|-------|-------------|
| Clean | `secondary/active` | No uncommitted changes |
| Modified | `warning/warning-strong` | Has uncommitted changes |
| Not a repo | Hidden | Plugin not shown |
