# GitLab Plugin
 
The `gitlab` plugin monitors your GitLab repositories (both GitLab.com and Self-hosted) to display the count of open Issues and Merge Requests.
 
## Configuration
 
### Basic Settings
 
| Option | Default | Description |
| :--- | :--- | :--- |
| `@powerkit_plugin_gitlab_repos` | `gitlab-org/gitlab` | Comma-separated list of repositories (owner/repo) |
| `@powerkit_plugin_gitlab_token` | `` | Private Token (Required for private repos/higher limits) |
| `@powerkit_plugin_gitlab_url` | `https://gitlab.com` | Base URL (Change for self-hosted instances) |
| `@powerkit_plugin_gitlab_separator` | ` | ` | Separator between parts (issues/MRs) |
 
### Visibility & Icons
 
| Option | Default | Description |
| :--- | :--- | :--- |
| `@powerkit_plugin_gitlab_show_issues` | `on` | Show open issues count |
| `@powerkit_plugin_gitlab_show_mrs` | `on` | Show open merge requests count |
| `@powerkit_plugin_gitlab_icon_issue` | `` | Icon for Issues |
| `@powerkit_plugin_gitlab_icon_mr` | `` | Icon for Merge Requests |
 
### Self-Hosted Instances
 
To use with a self-hosted GitLab instance, set the URL and Token:
 
```bash
set -g @powerkit_plugin_gitlab_url "https://gitlab.example.com"
set -g @powerkit_plugin_gitlab_token "your-private-token"
set -g @powerkit_plugin_gitlab_repos "group/project"
```
 
## Output
 
The plugin displays the **aggregated** count of all monitored repositories.
 
- **Format**: `ICON ISSUES | ICON MRS` (default `|`)
- **Customize separator**:

```bash
set -g @powerkit_plugin_gitlab_separator ' / '
```

- **Example**: `  10 |  2` (10 Issues, 2 MRs total)
 
If there is no activity (0 issues and 0 MRs), the plugin is hidden automatically.
 
## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `curl` | Yes | HTTP client for API requests |
| `jq` | Yes | JSON processor for parsing API responses |
