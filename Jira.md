# Jira Plugin

Display Jira issues assigned to you in your tmux status bar.

## Basic Usage

```bash
set -g @powerkit_plugins 'jira'
set -g @powerkit_plugin_jira_url 'https://company.atlassian.net'
set -g @powerkit_plugin_jira_email 'you@company.com'
set -g @powerkit_plugin_jira_api_token 'your-api-token'
```

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_jira_icon` | `` | Plugin icon |
| `@powerkit_plugin_jira_url` | `` | Jira instance URL |
| `@powerkit_plugin_jira_email` | `` | Your Jira email |
| `@powerkit_plugin_jira_api_token` | `` | Jira API token |
| `@powerkit_plugin_jira_project` | `` | Filter by project key |
| `@powerkit_plugin_jira_jql` | `` | Custom JQL query |
| `@powerkit_plugin_jira_format` | `breakdown` | Display format (count/current/breakdown) |
| `@powerkit_plugin_jira_separator` | ` \| ` | Separator between status counts |
| `@powerkit_plugin_jira_warning_threshold` | `10` | Issues count for warning color |
| `@powerkit_plugin_jira_cache_ttl` | `300` | Cache time in seconds |

## Status Icons

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_jira_icon_progress` | `` | In Progress icon |
| `@powerkit_plugin_jira_icon_todo` | `` | Backlog/To Do icon |
| `@powerkit_plugin_jira_icon_blocked` | `` | Blocked icon |

## Keybinding Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_jira_selector_key` | `C-j` | Open issue selector popup |
| `@powerkit_plugin_jira_selector_width` | `80%` | Popup width |
| `@powerkit_plugin_jira_selector_height` | `80%` | Popup height |
| `@powerkit_plugin_jira_selector_cache_ttl` | `7200` | Selector cache time (2 hours) |

## Getting an API Token

1. Go to [Atlassian Account Security](https://id.atlassian.com/manage-profile/security/api-tokens)
2. Click "Create API token"
3. Give it a descriptive label
4. Copy the token and set it in your tmux config

## Configuration Examples

### Basic Setup

```bash
set -g @powerkit_plugin_jira_url 'https://mycompany.atlassian.net'
set -g @powerkit_plugin_jira_email 'developer@company.com'
set -g @powerkit_plugin_jira_api_token 'ATATT3xFfGF0...'
```

### Filter by Project

```bash
set -g @powerkit_plugin_jira_project 'MYPROJ'
# Only shows issues from MYPROJ project
```

### Show Current In-Progress Issue

```bash
set -g @powerkit_plugin_jira_format 'current'
# Output: PROJ-123 instead of issue count
```

### Show Simple Count

```bash
set -g @powerkit_plugin_jira_format 'count'
# Output: 12 (total unresolved issues)
```

### Show Status Breakdown (default)

```bash
set -g @powerkit_plugin_jira_format 'breakdown'
# Output: 2 | 5 | 1 (In Progress | Backlog | Blocked)
```

### Custom JQL Query

```bash
# High priority issues only
set -g @powerkit_plugin_jira_jql 'assignee = currentUser() AND priority = High AND resolution = Unresolved'
```

### Custom Warning Threshold

```bash
# Show warning color when more than 5 issues
set -g @powerkit_plugin_jira_warning_threshold '5'
```

### Faster Updates

```bash
# Update every minute
set -g @powerkit_plugin_jira_cache_ttl '60'
```

### Custom Status Icons

```bash
set -g @powerkit_plugin_jira_icon_progress '🔵'
set -g @powerkit_plugin_jira_icon_todo '🟡'
set -g @powerkit_plugin_jira_icon_blocked '🔴'
```

## Display Formats

### Breakdown Format (default)
Shows the number of issues by status category:
```
2 | 5 | 1
```
- `` In Progress (2 issues)
- `` Backlog/To Do (5 issues)
- `` Blocked (1 issue)

Issues are classified as "blocked" if their status name contains:
- blocked, impediment, waiting, on hold, paused

### Count Format
Shows the total number of unresolved issues assigned to you:
```
12
```

### Current Format
Shows the key of your current in-progress issue:
```
PROJ-123
```

## Interactive Issue Selector

Press `prefix + Ctrl+j` (default) to open an interactive issue browser:

- Browse all your assigned issues
- Issues are color-coded by status
- Select an issue to open it in your browser
- Uses fzf for fuzzy searching

## CLI Interface

The helper script can be called directly:

```bash
# Open interactive issue selector
bash ~/.config/tmux/plugins/tmux-powerkit/src/helpers/jira_issue_selector.sh
```

## Default JQL Query

When no custom JQL is provided, the plugin uses:
```
assignee = currentUser() AND resolution = Unresolved ORDER BY priority DESC, updated DESC
```

If a project is specified, it adds:
```
AND project = PROJECT_KEY
```

## Warning Colors

The plugin changes color when issue count exceeds the threshold:

| Condition | Color |
|-----------|-------|
| Issues < threshold | Default accent |
| Issues >= threshold | Warning color |

## Dependencies

| Dependency | Required | Purpose |
|------------|----------|---------|
| `curl` | Yes | API requests |
| `jq` | Yes | JSON parsing |
| `fzf` | For selector | Interactive selection |

## Security Notes

- Store your API token securely
- Consider using environment variables or a secrets manager
- The token is sent via Basic Auth over HTTPS
- Never commit tokens to version control

Example using environment variable:
```bash
set -g @powerkit_plugin_jira_api_token "$JIRA_API_TOKEN"
```

## Platform Support

| Platform | Support |
|----------|---------|
| Linux | ✅ |
| macOS | ✅ |
| WSL | ✅ |

## Example Output

```
# Breakdown format (default)
2 | 5 | 1

# Count format
12

# Current format
PROJ-123

# With warning (count >= threshold)
15  (displayed in warning color)
```

## Troubleshooting

### No output
- Verify URL, email, and API token are correct
- Check that you have issues assigned to you
- Test the API token with curl:
  ```bash
  curl -u "email:token" "https://company.atlassian.net/rest/api/3/myself"
  ```

### Wrong issue count
- Check if custom JQL is filtering correctly
- Verify project key is correct
- Look at the default JQL and adjust if needed

### Interactive selector not working
- Ensure `fzf` is installed
- Check that the keybinding is not conflicting with another

## All Options

| Option | Default | Description |
|--------|---------|-------------|
| `icon` | `` | Plugin icon |
| `url` | `` | Jira instance URL |
| `email` | `` | Your email |
| `api_token` | `` | API token |
| `project` | `` | Project filter |
| `jql` | `` | Custom JQL |
| `format` | `breakdown` | Display format |
| `separator` | ` \| ` | Status separator |
| `warning_threshold` | `10` | Warning threshold |
| `cache_ttl` | `300` | Cache seconds |
| `icon_progress` | `` | In Progress icon |
| `icon_todo` | `` | Backlog icon |
| `icon_blocked` | `` | Blocked icon |
| `selector_key` | `C-j` | Selector keybinding |
| `selector_width` | `80%` | Popup width |
| `selector_height` | `80%` | Popup height |
| `selector_cache_ttl` | `7200` | Selector cache (2h) |
