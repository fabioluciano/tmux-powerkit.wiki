# Cloud Plugin

Display current cloud provider context (AWS, GCP, Azure) to prevent deploying to the wrong environment.

## Features

- ☁️ Multi-cloud support (AWS, GCP, Azure)
- 🚨 **Production environment warnings** with color highlighting
- 🎯 Provider-specific icons
- 📍 Optional region/account display
- ⚡ Intelligent caching
- 🎨 Customizable format options

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `aws`, `gcloud`, or `az` | At least one | Cloud provider CLI (depends on which providers you use) |

Note: The plugin works without CLI tools for basic functionality by reading config files and environment variables. CLI tools are only needed for enhanced features like account ID display.

## Configuration

### Basic Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_cloud_icon` | `` | Default cloud icon |
| `@powerkit_plugin_cloud_icon_aws` | `` | AWS-specific icon |
| `@powerkit_plugin_cloud_icon_gcp` | `` | GCP-specific icon |
| `@powerkit_plugin_cloud_icon_azure` | `` | Azure-specific icon |
| `@powerkit_plugin_cloud_icon_multi` | `☁️` | Multiple providers icon |
| `@powerkit_plugin_cloud_accent_color` | `secondary` | Default accent color |
| `@powerkit_plugin_cloud_accent_color_icon` | `active` | Default icon accent color |
| `@powerkit_plugin_cloud_prod_accent_color` | `error` | Production warning accent color |

### Provider Selection

| Option | Description | Default |
|--------|-------------|---------|
| `@powerkit_plugin_cloud_providers` | Which providers to check | `all` |

**Provider Values:**
- `all` - Check all providers (default)
- `aws` - AWS only
- `gcp` - GCP only
- `azure` - Azure only
- `aws,gcp` - Multiple specific providers (comma-separated)

### Display Format

| Option | Description | Default |
|--------|-------------|---------|
| `@powerkit_plugin_cloud_format` | Display format | `short` |
| `@powerkit_plugin_cloud_show_account` | Show account/project ID | `false` |
| `@powerkit_plugin_cloud_show_region` | Show region | `true` |
| `@powerkit_plugin_cloud_max_length` | Maximum display length | `40` |
| `@powerkit_plugin_cloud_separator` | Separator between providers | ` \| ` |

**Format Values:**
- `short` - Clean format without provider prefix (e.g., `my-profile@us-east-1`)
- `full` - Include provider prefix (e.g., `aws:my-profile@us-east-1`)
- `icon-only` - Show only icon, no text

### Production Warning

| Option | Description | Default |
|--------|-------------|---------|
| `@powerkit_plugin_cloud_warn_on_prod` | Highlight production environments | `true` |
| `@powerkit_plugin_cloud_prod_keywords` | Keywords to detect production | `prod,production,prd` |

### Advanced Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_cloud_cache_ttl` | `120` | Cache duration in seconds |

## Examples

### Basic Usage - All Providers

```tmux
set -g @powerkit_plugins "cloud"
```

Shows all detected cloud contexts:
- AWS: `default@us-east-1`
- GCP: `my-project@us-central1`
- Azure: `production@eastus`

### AWS Only with Full Details

```tmux
set -g @powerkit_plugins "cloud"
set -g @powerkit_plugin_cloud_providers "aws"
set -g @powerkit_plugin_cloud_format "full"
set -g @powerkit_plugin_cloud_show_account "true"
```

Shows: `aws:my-profile@us-west-2:1234***`

### Production Warning (Recommended)

```tmux
set -g @powerkit_plugins "cloud"
set -g @powerkit_plugin_cloud_warn_on_prod "true"
set -g @powerkit_plugin_cloud_prod_keywords "prod,production,live,prd"
```

**Highlights in red** when any of these keywords appear in:
- AWS profile name
- GCP project name
- Azure subscription name
- Region name

### Compact Icon-Only Mode

```tmux
set -g @powerkit_plugins "cloud"
set -g @powerkit_plugin_cloud_format "icon-only"
```

Shows only the provider icon (AWS: , GCP: 󱇶, Azure: 󰠅)

### Multiple Providers with Custom Icons

```tmux
set -g @powerkit_plugins "cloud"
set -g @powerkit_plugin_cloud_providers "aws,gcp"
set -g @powerkit_plugin_cloud_icon_aws "🔶"
set -g @powerkit_plugin_cloud_icon_gcp "🔷"
set -g @powerkit_plugin_cloud_separator " • "
```

## Cloud Provider Detection

### AWS

The plugin detects AWS context from:

1. **Environment Variables** (highest priority)
   - `AWS_PROFILE` - Active profile name
   - `AWS_REGION` - Active region
   - `AWS_DEFAULT_PROFILE` - Fallback profile
   - `AWS_DEFAULT_REGION` - Fallback region

2. **AWS Config Files**
   - `~/.aws/config` - Profile and region settings
   - `~/.aws/credentials` - Credential profiles

3. **AWS CLI** (if installed)
   - `aws sts get-caller-identity` - For account ID

**Example output:**
- `default@us-east-1` (short format)
- `aws:production@eu-west-1` (full format)
- `aws:prod@us-west-2:1234***` (with account)

### GCP

The plugin detects GCP context from:

1. **Environment Variables** (highest priority)
   - `CLOUDSDK_CORE_PROJECT` - Active project
   - `CLOUDSDK_COMPUTE_REGION` - Active region
   - `GOOGLE_CLOUD_PROJECT` - Alternative project variable

2. **gcloud Config Files**
   - `~/.config/gcloud/configurations/config_default` - Default configuration

3. **gcloud CLI** (if installed)
   - `gcloud config get-value project` - Current project
   - `gcloud config get-value compute/region` - Current region

**Example output:**
- `my-project@us-central1` (short format)
- `gcp:my-prod-project@europe-west1` (full format)

### Azure

The plugin detects Azure context from:

1. **Environment Variables** (highest priority)
   - `AZURE_SUBSCRIPTION_ID` - Active subscription

2. **Azure Config Files**
   - `~/.azure/azureProfile.json` - Default subscription

3. **az CLI** (if installed)
   - `az account show` - Current subscription
   - `az config get defaults.location` - Default location

**Example output:**
- `Production@eastus` (short format)
- `azure:Production@eastus` (full format)

## Platform Support

### Universal ✅

Works on all platforms (Linux, macOS, WSL) as it reads from:
- Environment variables
- Configuration files
- Optional CLI tools (for enhanced features)

**No CLI tools required** for basic functionality - the plugin can read directly from config files and environment variables.

## Use Cases

### 1. Prevent Production Accidents

```tmux
set -g @powerkit_plugins "cloud"
set -g @powerkit_plugin_cloud_warn_on_prod "true"
set -g @powerkit_plugin_cloud_prod_accent_color "red"
```

Visual warning when working with production environments.

### 2. Multi-Account Workflows

```tmux
set -g @powerkit_plugins "cloud"
set -g @powerkit_plugin_cloud_providers "aws"
set -g @powerkit_plugin_cloud_show_account "true"
```

Always know which AWS account you're operating in.

### 3. Multi-Cloud DevOps

```tmux
set -g @powerkit_plugins "cloud"
set -g @powerkit_plugin_cloud_providers "all"
set -g @powerkit_plugin_cloud_separator " | "
```

See all active cloud contexts at once: `aws-prod@us-east-1 | my-gcp-project@us-central1`

### 4. Kubernetes + Cloud Context

```tmux
set -g @powerkit_plugins "kubernetes,cloud"
set -g @powerkit_plugin_cloud_providers "gcp,aws"
```

Pair with Kubernetes plugin to see both K8s cluster and cloud account.

## Troubleshooting

### Plugin Shows Nothing

**Check cloud credentials are configured:**

```bash
# AWS
echo $AWS_PROFILE
cat ~/.aws/config

# GCP
echo $CLOUDSDK_CORE_PROJECT
cat ~/.config/gcloud/configurations/config_default

# Azure
echo $AZURE_SUBSCRIPTION_ID
az account show
```

### Wrong Context Displayed

The plugin follows standard cloud CLI precedence:

1. **Environment variables** override everything
2. **Config files** are secondary
3. **CLI defaults** are last resort

**To force a specific context:**

```bash
# AWS
export AWS_PROFILE=production
export AWS_REGION=us-west-2

# GCP
export CLOUDSDK_CORE_PROJECT=my-project
export CLOUDSDK_COMPUTE_REGION=us-central1

# Azure
export AZURE_SUBSCRIPTION_ID=xxx-xxx-xxx
```

### Production Warning Not Working

Check your keyword configuration:

```tmux
set -g @powerkit_plugin_cloud_prod_keywords "prod,production,prd,live"
```

Keywords are **case-insensitive** and match anywhere in:
- Profile/subscription name
- Project name
- Region name

### Account ID Not Showing (AWS)

Account ID requires:
1. `aws` CLI installed
2. Valid credentials configured
3. Network access to AWS STS

```tmux
set -g @powerkit_plugin_cloud_show_account "true"
```

Test manually:
```bash
aws sts get-caller-identity
```

## Related Plugins

- [Kubernetes](Kubernetes.md) - K8s cluster context
- [Terraform](Terraform.md) - Terraform workspace (future)
- [Git](Git.md) - Git branch context

## Safety Best Practices

1. **Always enable production warnings:**
   ```tmux
   set -g @powerkit_plugin_cloud_warn_on_prod "true"
   ```

2. **Use clear naming conventions:**
   - AWS profiles: `prod-admin`, `dev-readonly`
   - GCP projects: `company-production`, `company-staging`
   - Azure: Include environment in subscription name

3. **Combine with other context plugins:**
   ```tmux
   set -g @powerkit_plugins "cloud,kubernetes,git"
   ```

4. **Review your configuration:**
   - Use `prefix + ?` to view all active options
   - Check which cloud contexts are detected
