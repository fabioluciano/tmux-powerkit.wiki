# Git Plugin

Display current Git repository information in your status bar.

## Overview

The Git plugin shows the current branch name and repository status. Essential for developers working with Git repositories.

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@theme_plugin_git_icon` | `` | Default icon |
| `@theme_plugin_git_accent_color` | `blue7` | Default accent color |
| `@theme_plugin_git_accent_color_icon` | `blue0` | Default icon accent color |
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
```

### Update Frequency

```bash
# More frequent updates for active development
set -g @theme_plugin_git_cache_ttl 2

# Less frequent (save resources)
set -g @theme_plugin_git_cache_ttl 10
```

## Output Format

Displays Git branch and status:

```
 main           # On main branch, clean
 feature ●      # On feature branch, uncommitted changes
 develop ●●     # On develop branch, multiple changes
```

### Status Indicators

| Symbol | Meaning |
|--------|---------|
| (none) | Clean working directory |
| ● | Uncommitted changes |
| ●● | Multiple files changed |
| ✗ | Merge conflicts |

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
set -g @theme_plugins 'datetime,git,docker,kubernetes'

# Custom Git icon
set -g @theme_plugin_git_icon ' '

# Magenta accent color
set -g @theme_plugin_git_accent_color 'magenta'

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
Combine with Docker and Kubernetes:
```bash
set -g @theme_plugins 'git,docker,kubernetes,hostname'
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

### Detached HEAD

When in detached HEAD state:
```
 (HEAD)     # Detached HEAD
```

### Submodules

The plugin shows the branch of the current submodule if you're inside one.

### Worktrees

Fully supports Git worktrees - shows the correct branch for each worktree.

## Tips

1. **Fast updates**: Set `cache_ttl` to 1 for responsive branch tracking
2. **Large repos**: Increase `cache_ttl` to reduce git command overhead
3. **Branch awareness**: Helps prevent accidental commits to wrong branch
4. **Status at a glance**: The ● indicator warns about uncommitted changes
5. **Multi-pane workflows**: Each pane shows its own Git status

## Related

- [Docker Plugin](Docker) - Monitor Docker containers
- [Kubernetes Plugin](Kubernetes) - Display K8s context
- [Hostname Plugin](Hostname) - Show current host
- [Performance & Caching](Performance-Caching) - Optimize Git command frequency
