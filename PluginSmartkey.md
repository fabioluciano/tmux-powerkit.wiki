# Plugin: smartkey

Display custom key-value data from environment variables or files with flexible formatting.

## Screenshot

```
 production          # Environment from $DEPLOY_ENV
 v2.3.1             # Version from file
 project-alpha      # Project name from $PROJECT_NAME
 🔒 secure-mode      # Custom indicator
```

## Requirements

| Property | Value |
|----------|-------|
| **Platform** | macOS, Linux, BSD, WSL |
| **Dependencies** | None |
| **Content Type** | static |
| **Presence** | conditional |

## Installation

No dependencies required.

## Quick Start

```bash
# Enable plugin
set -g @powerkit_plugins "smartkey"

# Set the environment variable or key to display
set -g @powerkit_plugin_smartkey_key "MY_CUSTOM_VAR"
```

## Configuration Example

```bash
# Enable plugin
set -g @powerkit_plugins "smartkey"

# Key or environment variable to display
set -g @powerkit_plugin_smartkey_key "DEPLOY_ENV"

# Alternative: read from file
set -g @powerkit_plugin_smartkey_file "$HOME/.current-project"

# Default value if key/file not found
set -g @powerkit_plugin_smartkey_default "unknown"

# Format string (%s will be replaced with value)
set -g @powerkit_plugin_smartkey_format "%s"

# Icon
set -g @powerkit_plugin_smartkey_icon ""

# Cache duration (seconds)
set -g @powerkit_plugin_smartkey_cache_ttl "30"

# Only show on threshold (not applicable for smartkey)
set -g @powerkit_plugin_smartkey_show_only_on_threshold "false"
```

## Options Reference

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `@powerkit_plugin_smartkey_key` | string | `` | Environment variable name to display |
| `@powerkit_plugin_smartkey_file` | string | `` | File path to read value from |
| `@powerkit_plugin_smartkey_default` | string | `` | Default value if key/file not found |
| `@powerkit_plugin_smartkey_format` | string | `%s` | Format string (`%s` replaced with value) |
| `@powerkit_plugin_smartkey_icon` | icon | `` | Plugin icon |
| `@powerkit_plugin_smartkey_cache_ttl` | number | `30` | Cache duration in seconds |
| `@powerkit_plugin_smartkey_show_only_on_threshold` | bool | `false` | Only show when threshold exceeded (N/A) |

## States

| State | Condition | Visibility |
|-------|-----------|------------|
| `active` | Value found (from env or file) | Visible |
| `inactive` | No value found and no default | Hidden |

## Health Levels

| Level | Condition | Color |
|-------|-----------|-------|
| `ok` | Always | Green |

## Context Values

| Context | Description |
|---------|-------------|
| `from_env` | Value read from environment variable |
| `from_file` | Value read from file |
| `default` | Using default value |
| `empty` | No value available |

## Value Resolution Order

The plugin checks for values in this order:

1. **File** (if `file` option is set and file exists)
2. **Environment Variable** (if `key` option is set)
3. **Default Value** (if `default` option is set)

## Format String

The `format` option allows custom formatting:

| Format | Example Value | Result |
|--------|---------------|--------|
| `%s` | `production` | `production` |
| `env:%s` | `production` | `env:production` |
| `[%s]` | `v2.1.0` | `[v2.1.0]` |
| `🔒 %s` | `secure` | `🔒 secure` |
| `%s mode` | `debug` | `debug mode` |

## Examples

### Display Environment Variable

```bash
set -g @powerkit_plugins "smartkey"
set -g @powerkit_plugin_smartkey_key "DEPLOY_ENV"

# In shell:
export DEPLOY_ENV="production"
```

Output: ` production`

### Display Project from File

```bash
set -g @powerkit_plugins "smartkey"
set -g @powerkit_plugin_smartkey_file "$HOME/.current-project"

# In shell:
echo "myproject" > ~/.current-project
```

Output: ` myproject`

### With Default Value

```bash
set -g @powerkit_plugins "smartkey"
set -g @powerkit_plugin_smartkey_key "BUILD_ID"
set -g @powerkit_plugin_smartkey_default "local"
```

Output: ` local` (if `$BUILD_ID` is not set)

### Custom Format

```bash
set -g @powerkit_plugins "smartkey"
set -g @powerkit_plugin_smartkey_key "APP_VERSION"
set -g @powerkit_plugin_smartkey_format "v%s"

# In shell:
export APP_VERSION="2.3.1"
```

Output: ` v2.3.1`

### Multiple SmartKeys

You can't use multiple smartkey plugins directly, but you can combine values:

```bash
# Use a wrapper script to combine values
set -g @powerkit_plugin_smartkey_key "COMBINED_STATUS"

# In your shell profile:
export COMBINED_STATUS="${PROJECT_NAME}-${DEPLOY_ENV}"
```

### Kubernetes Context

```bash
set -g @powerkit_plugins "smartkey"
set -g @powerkit_plugin_smartkey_key "KUBECONFIG_CONTEXT"
set -g @powerkit_plugin_smartkey_icon "☸"

# In shell:
export KUBECONFIG_CONTEXT=$(kubectl config current-context 2>/dev/null)
```

### Git Branch Alternative

```bash
set -g @powerkit_plugins "smartkey"
set -g @powerkit_plugin_smartkey_key "GIT_BRANCH"
set -g @powerkit_plugin_smartkey_icon ""

# In shell prompt:
export GIT_BRANCH=$(git branch --show-current 2>/dev/null)
```

## Use Cases

### Development Environment Indicator

```bash
set -g @powerkit_plugin_smartkey_key "NODE_ENV"
set -g @powerkit_plugin_smartkey_default "development"
set -g @powerkit_plugin_smartkey_format "[%s]"
```

### Build Version Display

```bash
set -g @powerkit_plugin_smartkey_file ".version"
set -g @powerkit_plugin_smartkey_format "v%s"
```

### Custom Project Status

```bash
set -g @powerkit_plugin_smartkey_key "PROJECT_STATUS"
set -g @powerkit_plugin_smartkey_icon "🔧"
```

### Active Profile/Config

```bash
set -g @powerkit_plugin_smartkey_key "AWS_PROFILE"
set -g @powerkit_plugin_smartkey_format "aws:%s"
```

## Troubleshooting

### Plugin Not Showing

1. Check if environment variable is set:
   ```bash
   echo $YOUR_VARIABLE
   ```

2. Verify the variable name matches:
   ```bash
   tmux show-options -g | grep smartkey_key
   ```

3. Check if file exists and is readable:
   ```bash
   cat "$HOME/.your-file"
   ```

### Wrong Value Displayed

- Values are cached for `cache_ttl` seconds
- Change the environment variable or file, then wait for cache to expire
- Or manually clear cache with the cache clear keybinding

### Value Not Updating

1. Check cache TTL:
   ```bash
   tmux show-options -g | grep smartkey_cache_ttl
   ```

2. Reduce cache duration for faster updates:
   ```bash
   set -g @powerkit_plugin_smartkey_cache_ttl "5"
   ```

3. Make sure environment variable is exported:
   ```bash
   export MY_VAR="value"  # Not just MY_VAR="value"
   ```

### File Value Not Working

1. Verify file path is absolute:
   ```bash
   set -g @powerkit_plugin_smartkey_file "$HOME/.myfile"  # Good
   set -g @powerkit_plugin_smartkey_file "~/.myfile"      # May not work
   ```

2. Check file permissions:
   ```bash
   ls -l "$HOME/.myfile"
   ```

3. Verify file contains data:
   ```bash
   cat "$HOME/.myfile"
   ```

## Related Plugins

- [PluginHostname](PluginHostname) - Display system hostname
- [PluginKubernetes](PluginKubernetes) - Kubernetes context display
- [PluginTerraform](PluginTerraform) - Terraform workspace
- [PluginCloud](PluginCloud) - Cloud provider profile
