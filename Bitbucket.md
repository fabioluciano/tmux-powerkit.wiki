# Bitbucket Plugin
 
The `bitbucket` plugin monitors your Bitbucket Cloud repositories to display the count of open Issues and Pull Requests.
 
## Configuration
 
### Basic Settings
 
| Option | Default | Description |
| :--- | :--- | :--- |
| `@powerkit_plugin_bitbucket_repos` | `workspace/repo_slug` | Comma-separated list of repositories |
| `@powerkit_plugin_bitbucket_token` | `` | App Password (username:app_password) |
| `@powerkit_plugin_bitbucket_url` | `https://api.bitbucket.org/2.0` | API Base URL |
| `@powerkit_plugin_bitbucket_separator` | ` | ` | Separator between parts (issues/PRs) |
 
### Visibility & Icons
 
| Option | Default | Description |
| :--- | :--- | :--- |
| `@powerkit_plugin_bitbucket_show_issues` | `on` | Show open issues count |
| `@powerkit_plugin_bitbucket_show_prs` | `on` | Show open pull requests count |
| `@powerkit_plugin_bitbucket_icon_issue` | `` | Icon for Issues |
| `@powerkit_plugin_bitbucket_icon_pr` | `` | Icon for Pull Requests |
 
### Authentication
 
Bitbucket Cloud requires an **App Password** for API access if your repositories are private or to avoid rate limits.
 
1. Go to **Personal Settings** > **App Passwords**.
2. Create a specific password with `Repositories:Read` and `Issues:Read` permissions.
3. Configure the token in format `username:password`:
 
```bash
set -g @powerkit_plugin_bitbucket_token "your_username:your_app_password"
```
 
## Output
 
The plugin displays the **aggregated** count of all monitored repositories.
 
- **Format**: `ICON ISSUES | ICON PRS` (default `|`)
- **Customize separator**:

```bash
set -g @powerkit_plugin_bitbucket_separator ' / '
```

- **Example**: `  5 |  1` (5 Issues, 1 PR total)
 
If there is no activity (0 issues and 0 PRs), the plugin is hidden automatically.
 
## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `curl` | Yes | HTTP client for API requests |
| `jq` | Yes | JSON processor for parsing API responses |
