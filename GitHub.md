# GitHub Plugin

Monitor GitHub repositories for open issues, pull requests, and PR comments.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `curl` | Yes | HTTP client for API requests |
| `jq` | Yes | JSON processor for parsing API responses |
| `gh` | No | GitHub CLI for enhanced features (optional) |

## Basic Usage

```bash
set -g @powerkit_plugins 'github'
```

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_github_icon` | `` | GitHub icon |
| `@powerkit_plugin_github_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_github_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_github_repos` | `tmux-powerkit/tmux-powerkit` | Comma-separated list of repositories (owner/repo) |
| `@powerkit_plugin_github_filter_user` | `` | Filter items by specific user (in issues/PRs/comments) |
| `@powerkit_plugin_github_show_comments` | `off` | Show PR comment counts |
| `@powerkit_plugin_github_token` | `` | GitHub Personal Access Token (PAT) |
| `@powerkit_plugin_github_format` | `compact` | Display format (`compact` or `detailed`) |
| `@powerkit_plugin_github_warning_threshold` | `10` | Issue count threshold for warning color |
| `@powerkit_plugin_github_warning_accent_color` | `warning` | Warning accent color |
| `@powerkit_plugin_github_warning_accent_color_icon` | `warning-strong` | Warning icon accent color |
| `@powerkit_plugin_github_cache_ttl` | `300` | Cache time in seconds |
| `@powerkit_plugin_github_separator` | ` | ` | Separator between parts (issues/PRs/comments) |

## Configuration Examples

### Repositories
 
**Single repository (must include owner):**
```bash
set -g @powerkit_plugin_github_repos 'owner/repo'
```
 
**Multiple repositories:**
```bash
set -g @powerkit_plugin_github_repos 'owner1/repo1,owner2/repo2'
```

### Authentication (Recommended)

To avoid API rate limits (60 req/hr vs 5000 req/hr), provide a Personal Access Token:

```bash
set -g @powerkit_plugin_github_token 'your_github_pat'
```

### Filtering

Show only issues/PRs created by or assigned to you across all monitored repos:

```bash
set -g @powerkit_plugin_github_filter_user 'your-username'
```

### PR Comments

Enable counting comments on open Pull Requests:

```bash
set -g @powerkit_plugin_github_show_comments 'on'
```

## Output Formats
 
Display is the **sum** of all configured repositories.
 
By default, parts are joined with ` | `. You can customize:

```bash
set -g @powerkit_plugin_github_separator ' / '
```

**Compact (Default):** ` 3 |  1` (3 issues, 1 PR total)
**Detailed:** ` 3i |  1p`
**With Comments:** ` 3 |  1 | 5`
 
```bash
set -g @powerkit_plugin_github_format 'detailed'
```

## Behavior

The plugin:
1. Checks API availability
2. Fetches issue and PR counts for configured repositories
3. Applies user filters if configured
4. Caches results for `cache_ttl` seconds (default 300)
5. Hides itself if there is no activity (0 issues/PRs)

## Platform Support

| Platform | Support | Notes |
|----------|---------|-------|
| Linux | ✅ | Requires `curl`, `jq` |
| macOS | ✅ | Requires `curl`, `jq` |
| WSL | ✅ | Requires `curl`, `jq` |
