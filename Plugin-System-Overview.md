# Plugin System Overview

PowerKit includes 42+ built-in plugins organized by category. Each plugin is fully customizable with semantic colors, icons, and behavior options.

## Enabling Plugins

Plugins are enabled via the `@powerkit_plugins` option:

```bash
set -g @powerkit_plugins 'datetime,battery,cpu,memory,git'
```

**Note:** Plugins appear in the order specified.

## Plugin Categories

### 📅 Time & Date

| Plugin | Description | Documentation |
|--------|-------------|---------------|
| `datetime` | Customizable date and time | [Datetime](Datetime) |
| `timezones` | Multiple time zones | [Timezones](Timezones) |

### 🌡️ System Monitoring

| Plugin | Description | Documentation |
|--------|-------------|---------------|
| `cpu` | CPU usage with thresholds | [CPU](CPU) |
| `gpu` | GPU utilization | [GPU](GPU) |
| `memory` | RAM usage | [Memory](Memory) |
| `disk` | Disk space | [Disk](Disk) |
| `loadavg` | System load average | [LoadAvg](LoadAvg) |
| `temperature` | CPU temperature | [Temperature](Temperature) |
| `fan` | Fan speed (RPM) | [Fan](Fan) |
| `uptime` | System uptime | [Uptime](Uptime) |
| `brightness` | Screen brightness | [Brightness](Brightness) |
| `iops` | Disk I/O statistics | [IOPS](IOPS) |

### 🌐 Network & Connectivity

| Plugin | Description | Documentation |
|--------|-------------|---------------|
| `network` | Bandwidth monitoring | [Network](Network) |
| `wifi` | WiFi status | [WiFi](WiFi) |
| `vpn` | VPN connection | [VPN](VPN) |
| `external_ip` | Public IP address | [External_IP](External_IP) |
| `ping` | Network latency | [Ping](Ping) |
| `ssh` | SSH session indicator | [SSH](SSH) |
| `bluetooth` | Bluetooth devices | [Bluetooth](Bluetooth) |
| `weather` | Weather display | [Weather](Weather) |

### 💻 Development

| Plugin | Description | Documentation |
|--------|-------------|---------------|
| `git` | Git branch & status | [Git](Git) |
| `github` | GitHub issues & PRs | [GitHub](GitHub) |
| `gitlab` | GitLab issues & MRs | [GitLab](GitLab) |
| `bitbucket` | Bitbucket issues & PRs | [Bitbucket](Bitbucket) |
| `kubernetes` | K8s context | [Kubernetes](Kubernetes) |
| `cloud` | Cloud provider (AWS/GCP/Azure) | [Cloud](Cloud) |
| `cloudstatus` | Cloud provider status pages | [CloudStatus](CloudStatus) |
| `terraform` | Terraform/OpenTofu workspace | [Terraform](Terraform) |
| `jira` | Jira issues assigned to you | [Jira](Jira) |

### 🔐 Security

| Plugin | Description | Documentation |
|--------|-------------|---------------|
| `smartkey` | Hardware security keys | [SmartKey](SmartKey) |
| `bitwarden` | Bitwarden vault status | [Bitwarden](Bitwarden) |

### 🎵 Media & Audio

| Plugin | Description | Documentation |
|--------|-------------|---------------|
| `audiodevices` | Audio device selector | [AudioDevices](AudioDevices) |
| `microphone` | Microphone status | [Microphone](Microphone) |
| `nowplaying` | Media player info | [NowPlaying](NowPlaying) |
| `volume` | Volume level | [Volume](Volume) |
| `camera` | Camera status | [Camera](Camera) |

### 📦 Package Managers

| Plugin | Description | Documentation |
|--------|-------------|---------------|
| `packages` | Package updates | [Packages](Packages) |

### 🖥️ System Info

| Plugin | Description | Documentation |
|--------|-------------|---------------|
| `battery` | Battery status | [Battery](Battery) |
| `hostname` | System hostname | [Hostname](Hostname) |

### ⏱️ Productivity

| Plugin | Description | Documentation |
|--------|-------------|---------------|
| `pomodoro` | Pomodoro timer | [Pomodoro](Pomodoro) |

### 📈 Finance

| Plugin | Description | Documentation |
|--------|-------------|---------------|
| `crypto` | Cryptocurrency prices | [Crypto](Crypto) |
| `stocks` | Stock prices | [Stocks](Stocks) |

### 🔌 External Plugins

| Feature | Description | Documentation |
|---------|-------------|---------------|
| `external()` | Integrate external tmux plugins | [External Plugins](External-Plugins) |

## Common Plugin Options

All plugins support these common options:

### Icon
```bash
set -g @powerkit_plugin_<name>_icon '󰋼'
```

### Colors (Semantic)
```bash
# Content background color
set -g @powerkit_plugin_<name>_accent_color 'secondary'

# Icon background color
set -g @powerkit_plugin_<name>_accent_color_icon 'active'
```

### Cache TTL
```bash
# Cache time in seconds
set -g @powerkit_plugin_<name>_cache_ttl '30'
```

## Semantic Colors

Plugins use semantic color names that work across all themes:

| Color | Description | Use Case |
|-------|-------------|----------|
| `primary` | Primary brand color | Main highlights |
| `secondary` | Secondary color | Default plugin background |
| `accent` | Accent color | Special highlights |
| `active` | Active/selected state | Icon backgrounds |
| `success` | Success state | Good values |
| `warning` | Warning state | Warning thresholds |
| `error` | Error state | Critical thresholds |
| `info` | Informational | Neutral info |
| `disabled` | Disabled state | Inactive items |

## Threshold Colors

Many plugins support dynamic colors based on thresholds:

```bash
# Warning threshold (e.g., 70%)
set -g @powerkit_plugin_cpu_warning_threshold '70'
set -g @powerkit_plugin_cpu_warning_accent_color 'warning'
set -g @powerkit_plugin_cpu_warning_accent_color_icon 'warning-strong'

# Critical threshold (e.g., 90%)
set -g @powerkit_plugin_cpu_critical_threshold '90'
set -g @powerkit_plugin_cpu_critical_accent_color 'error'
set -g @powerkit_plugin_cpu_critical_accent_color_icon 'error-strong'
```

## Plugin Visibility

Some plugins support conditional visibility:

```bash
# Show only when condition met
set -g @powerkit_plugin_camera_show 'on'
set -g @powerkit_plugin_camera_show_when_inactive 'false'

# Show modes: on, off, both, input, output, etc.
set -g @powerkit_plugin_audiodevices_show 'both'
```

## Interactive Keybindings

Some plugins provide keybindings even when not visible in the status bar. All keybindings use the `Ctrl` modifier (`prefix + Ctrl+key`) for cross-platform compatibility:

| Plugin | Keybinding | Action |
|--------|------------|--------|
| Core | `prefix + Ctrl-e` | Options viewer |
| Core | `prefix + Ctrl-y` | Keybindings viewer |
| Core | `prefix + Ctrl-r` | Theme selector |
| Core | `prefix + Ctrl-d` | Clear all caches (refresh) |
| `audiodevices` | `prefix + Ctrl-q` | Audio input selector |
| `audiodevices` | `prefix + Ctrl-u` | Audio output selector |
| `kubernetes` | `prefix + Ctrl-g` | Context selector |
| `kubernetes` | `prefix + Ctrl-s` | Namespace selector |
| `terraform` | `prefix + Ctrl-f` | Workspace selector |
| `bitwarden` | `prefix + Ctrl-v` | Password selector |
| `bitwarden` | `prefix + Ctrl-w` | Unlock vault |
| `pomodoro` | `prefix + Ctrl-p` | Toggle timer |
| `jira` | `prefix + Ctrl-j` | Issue selector |

See [Interactive Keybindings](Interactive-Keybindings) for full documentation.

## Platform Compatibility

| Plugin | Linux | macOS | WSL |
|--------|-------|-------|-----|
| `audiodevices` | ✅ | ✅ | ✅ |
| `battery` | ✅ | ✅ | ✅ |
| `bitbucket` | ✅ | ✅ | ✅ |
| `bitwarden` | ✅ | ✅ | ✅ |
| `bluetooth` | ✅ | ✅ | ⚠️ |
| `brightness` | ✅ | ❌ | ✅ |
| `camera` | ✅ | ❌ | ❌ |
| `cloud` | ✅ | ✅ | ✅ |
| `cloudstatus` | ✅ | ✅ | ✅ |
| `cpu` | ✅ | ✅ | ✅ |
| `datetime` | ✅ | ✅ | ✅ |
| `disk` | ✅ | ✅ | ✅ |
| `external_ip` | ✅ | ✅ | ✅ |
| `fan` | ✅ | ⚠️ | ✅ |
| `git` | ✅ | ✅ | ✅ |
| `github` | ✅ | ✅ | ✅ |
| `gitlab` | ✅ | ✅ | ✅ |
| `gpu` | ✅ | ⚠️ | ✅ |
| `hostname` | ✅ | ✅ | ✅ |
| `kubernetes` | ✅ | ✅ | ✅ |
| `loadavg` | ✅ | ✅ | ✅ |
| `memory` | ✅ | ✅ | ✅ |
| `microphone` | ✅ | ❌ | ⚠️ |
| `network` | ✅ | ✅ | ✅ |
| `nowplaying` | ✅ | ✅ | ✅ |
| `packages` | ✅ | ✅ | ✅ |
| `ping` | ✅ | ✅ | ✅ |
| `smartkey` | ✅ | ✅ | ❌ |
| `ssh` | ✅ | ✅ | ✅ |
| `temperature` | ✅ | ⚠️ | ⚠️ |
| `terraform` | ✅ | ✅ | ✅ |
| `timezones` | ✅ | ✅ | ✅ |
| `uptime` | ✅ | ✅ | ✅ |
| `volume` | ✅ | ✅ | ⚠️ |
| `vpn` | ✅ | ✅ | ⚠️ |
| `weather` | ✅ | ✅ | ✅ |
| `wifi` | ✅ | ✅ | ❌ |
| `pomodoro` | ✅ | ✅ | ✅ |
| `crypto` | ✅ | ✅ | ✅ |
| `stocks` | ✅ | ✅ | ✅ |
| `jira` | ✅ | ✅ | ✅ |
| `iops` | ✅ | ✅ | ✅ |

**Legend:** ✅ Full | ⚠️ Partial | ❌ Not supported

## Example Configurations

### Developer Setup
```bash
set -g @powerkit_plugins 'datetime,git,cloud,kubernetes,cpu,memory'
```

### System Monitor
```bash
set -g @powerkit_plugins 'datetime,cpu,memory,disk,loadavg,temperature,network'
```

### Media Setup
```bash
set -g @powerkit_plugins 'datetime,nowplaying,volume,audiodevices,microphone'
```

### Security Focus
```bash
set -g @powerkit_plugins 'datetime,smartkey,bitwarden,vpn,external_ip,wifi'
```

## Next Steps

- Click on any plugin in the table above for detailed documentation
- [Custom Colors & Theming](Custom-Colors-Theming) - Advanced color customization
- [Performance & Caching](Performance-Caching) - Optimize plugin performance
