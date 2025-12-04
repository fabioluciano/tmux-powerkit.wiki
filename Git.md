# Git Plugin

Display current Git repository information in your status bar.

## Overview

The Git plugin shows the current branch name and repository status. Essential for developers working with Git repositories.

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@theme_plugin_git_icon` | `` | Default icon |
| `@theme_plugin_git_accent_color` | `blue7` | Default accent color (clean repository) |
| `@theme_plugin_git_accent_color_icon` | `blue0` | Default icon accent color (clean repository) |
| `@theme_plugin_git_modified_accent_color` | `yellow` | Accent color when repository has modifications |
| `@theme_plugin_git_modified_accent_color_icon` | `orange` | Icon accent color when repository has modifications |
| `@theme_plugin_git_cache_ttl` | `5` | Cache time in seconds |

**Output format:** `branch ~changed +untracked`

## Configuration Examples

### Basic Setup

```bash
set -g @theme_plugins 'git'
```

### Custom Icon and Colors

```bash
# Alternative icons
set -g @theme_plugin_git_icon ''
set -g @theme_plugin_git_accent_color 'magenta'

# Custom colors for modified repositories
set -g @theme_plugin_git_modified_accent_color 'red'
set -g @theme_plugin_git_modified_accent_color_icon 'red1'
```

### Update Frequency

```bash
# More frequent updates for active development
set -g @theme_plugin_git_cache_ttl 2

# Less frequent (save resources)
set -g @theme_plugin_git_cache_ttl 10
```

## Output Format

Displays Git branch and status with dynamic colors:

```
 main           # On main branch, clean (blue theme)
 feature ~2     # On feature branch, 2 modified files (yellow theme)
 develop ~3 +1  # On develop branch, 3 modified + 1 untracked (yellow theme)
```

### Status Indicators

| Symbol | Meaning |
|--------|---------|
| (none) | Clean working directory |
| `~N` | N modified files |
| `+N` | N untracked files |
| `~N +M` | N modified + M untracked files |

### Color Indicators

| Color | Meaning |
|-------|---------|
| Blue (default) | Clean working directory |
| Yellow (default) | Repository has modifications (staged, unstaged, or untracked files) |

## Behavior

### When Git is Available

Shows current branch name and status when:
- ✅ Current directory is inside a Git repository
- ✅ `.git` directory exists in current or parent directories
- ✅ `git` command is available in PATH

### When Git is Not Available

The plugin is hidden when:
- ❌ Not in a Git repository
- ❌ `git` command not found
- ❌ Outside tmux pane's current directory

## Platform Support

| Platform | Status | Requirements |
|----------|--------|--------------|
| macOS | ✅ Full | Git installed |
| Linux | ✅ Full | Git installed |
| BSD | ✅ Full | Git installed |
| Windows (WSL) | ✅ Full | Git installed in WSL |

## Repository Detection

The plugin automatically detects Git repositories by:

1. Checking current pane's working directory
2. Looking for `.git` directory
3. Running `git rev-parse --abbrev-ref HEAD` to get branch name
4. Checking `git status --porcelain` for changes

## Complete Example

```bash
# Enable Git plugin for development
set -g @theme_plugins 'datetime,git,kubernetes'

# Custom Git icon
set -g @theme_plugin_git_icon ' '

# Clean repository colors (blue theme)
set -g @theme_plugin_git_accent_color 'blue'
set -g @theme_plugin_git_accent_color_icon 'blue1'

# Modified repository colors (red theme for urgency)
set -g @theme_plugin_git_modified_accent_color 'red'
set -g @theme_plugin_git_modified_accent_color_icon 'red1'

# Update every second for responsive status
set -g @theme_plugin_git_cache_ttl 1
```

## Use Cases

### Software Development
Essential for tracking current branch:
```bash
set -g @theme_plugins 'git,datetime,cpu,memory'
```

### DevOps
Combine with Kubernetes:
```bash
set -g @theme_plugins 'git,kubernetes,hostname'
```

### Multiple Repositories
Quickly identify which repo you're working in:
```bash
set -g @theme_plugin_git_cache_ttl 1  # Fast updates when switching repos
```

## Troubleshooting

### Git branch not showing

1. **Verify you're in a Git repo**:
   ```bash
   git status
   ```

2. **Check Git is installed**:
   ```bash
   which git
   ```

3. **Test plugin directly**:
   ```bash
   cd /path/to/your/repo
   ~/.tmux/plugins/tmux-tokyo-night/src/plugin/git.sh
   ```

4. **Verify pane directory**:
   ```bash
   tmux display-message -p '#{pane_current_path}'
   ```

### Status not updating

- **Cache TTL**: Reduce to 1 second for immediate updates
- **Git changes**: Plugin detects changes via `git status --porcelain`
- **Reload**: Try `tmux source ~/.tmux.conf`

### Wrong branch displayed

- **Stale cache**: Wait for cache TTL to expire or reload tmux
- **Detached HEAD**: Plugin shows "(no branch)" for detached HEAD state
- **Submodules**: Ensure you're in the correct submodule directory

## Performance

- **Update frequency**: Configurable via `cache_ttl` (default: 2s)
- **Cache**: Cached to avoid running git commands constantly
- **CPU impact**: Low (git commands are fast on most repos)
- **Large repos**: Consider increasing `cache_ttl` to 5-10s for very large repositories

## Advanced Features

### Dynamic Color Changes

The plugin automatically changes colors based on repository status:

- **Clean repository**: Uses default theme colors (blue)
- **Modified repository**: Switches to warning colors (yellow/orange)
- **Customizable**: Both color sets can be customized independently

This provides immediate visual feedback about your working directory state.

### Detached HEAD

When in detached HEAD state:
```
 (HEAD)     # Detached HEAD (yellow if changes, blue if clean)
```

### Submodules

The plugin shows the branch of the current submodule if you're inside one, with appropriate color coding.

### Worktrees

Fully supports Git worktrees - shows the correct branch and status for each worktree.

## Tips

1. **Fast updates**: Set `cache_ttl` to 1 for responsive branch tracking
2. **Large repos**: Increase `cache_ttl` to reduce git command overhead
3. **Branch awareness**: Helps prevent accidental commits to wrong branch
4. **Visual status**: Color changes provide immediate feedback about repository state
5. **Custom urgency**: Use red colors for modifications to create urgency
6. **Multi-pane workflows**: Each pane shows its own Git status with appropriate colors

## Related

- [Cloud Plugin](Cloud) - Monitor cloud context (AWS/GCP/Azure)
- [Kubernetes Plugin](Kubernetes) - Display K8s context
- [Hostname Plugin](Hostname) - Show current host
- [Performance & Caching](Performance-Caching) - Optimize Git command frequency
