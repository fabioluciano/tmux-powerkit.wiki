# Plugin: aiquotas

Monitor AI provider quotas, token usage, balances, and rate limits from their APIs.

## Requirements

- `curl`
- `jq`
- An environment variable with credentials for every enabled provider

The plugin is conditional: it stays hidden when no configured provider returns usable data.

## Quick Start

Enable the plugin and select the providers to monitor:

```bash
set -g @powerkit_plugins "aiquotas"
set -g @powerkit_plugin_aiquotas_providers "anthropic,openai,deepseek,minimax"
```

Export only the credentials for providers you enable. Do not put API keys in `tmux.conf`.

```bash
export ANTHROPIC_ADMIN_KEY="..." # ANTHROPIC_API_KEY also works
export OPENAI_ADMIN_KEY="..."    # OPENAI_API_KEY also works
export DEEPSEEK_API_KEY="..."
export MINIMAX_API_KEY="..."
export ZAI_API_KEY="..."
export KIMI_CODE_API_KEY="..."
```

## Supported Providers

| Provider | Identifier | Credential | Data |
|----------|------------|------------|------|
| Anthropic | `anthropic` | `ANTHROPIC_ADMIN_KEY` or `ANTHROPIC_API_KEY` | Usage and cost records |
| OpenAI | `openai` | Codex OAuth or `OPENAI_ADMIN_KEY` / `OPENAI_API_KEY` | ChatGPT Plus/Pro quota, or API usage and cost |
| DeepSeek | `deepseek` | `DEEPSEEK_API_KEY` | Account balance |
| MiniMax | `minimax` | `MINIMAX_API_KEY` | Token-plan quota |
| Z.ai | `zai` | `ZAI_API_KEY` | GLM Coding Plan quota |
| Kimi Code | `kimicode` | `KIMI_CODE_API_KEY` | Kimi Code quota (5h/weekly) |

Add providers explicitly when they are not part of the default list:

```bash
set -g @powerkit_plugin_aiquotas_providers "anthropic,openai,deepseek,minimax,zai,kimicode"
```

## Configuration

```bash
set -g @powerkit_plugin_aiquotas_providers "anthropic,openai"
set -g @powerkit_plugin_aiquotas_format "compact"
set -g @powerkit_plugin_aiquotas_compact_content "true"
set -g @powerkit_plugin_aiquotas_show_percent "left"
set -g @powerkit_plugin_aiquotas_warning_threshold "80"
set -g @powerkit_plugin_aiquotas_critical_threshold "95"
set -g @powerkit_plugin_aiquotas_cache_ttl "300"
```

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_aiquotas_providers` | `anthropic,openai,deepseek,minimax` | Comma-separated provider identifiers |
| `@powerkit_plugin_aiquotas_separator` | ` \| ` | Separator between provider summaries |
| `@powerkit_plugin_aiquotas_timeout` | `5` | HTTP timeout in seconds |
| `@powerkit_plugin_aiquotas_format` | `compact` | `compact` or `detailed` output |
| `@powerkit_plugin_aiquotas_compact_content` | `false` | Use short provider labels, omit redundant `left`, and render USD balances with `$` in compact output |
| `@powerkit_plugin_aiquotas_openai_source` | `api` | Use `api` for OpenAI API usage/cost, or `codex` for ChatGPT Plus/Pro quota |
| `@powerkit_plugin_aiquotas_openai_codex_auth_file` | `~/.codex/auth.json` | Codex OAuth source for ChatGPT Plus/Pro quota; API-key usage is used when unavailable |
| `@powerkit_plugin_aiquotas_show_percent` | `left` | Display both used and remaining percentages with `both`; otherwise shows remaining percentage |
| `@powerkit_plugin_aiquotas_show_x_of_y` | `false` | Include raw used/limit values for quota records |
| `@powerkit_plugin_aiquotas_show_video` | `false` | Include MiniMax video bonus quota |
| `@powerkit_plugin_aiquotas_min_limit` | `1` | Hide quota records below this limit; use `0` to disable filtering |
| `@powerkit_plugin_aiquotas_warning_threshold` | `80` | Warning when quota consumption reaches this percentage |
| `@powerkit_plugin_aiquotas_critical_threshold` | `95` | Error when quota consumption reaches this percentage |
| `@powerkit_plugin_aiquotas_cache_ttl` | `300` | Cache duration in seconds |

### Provider Filters and Endpoint Overrides

Anthropic and OpenAI accept optional model, project, workspace, API-key, user, and grouping filters. Their endpoints can also be overridden through the corresponding `*_url` options. MiniMax accepts `minimax_schema` for a custom response mapping. These advanced options are intended for provider-compatible private endpoints and non-default reporting scopes.

Every endpoint must use `https://`; redirects are refused. A provider's own key
(for example `OPENAI_ADMIN_KEY`) is sent only to that provider's default URL.
When you point an endpoint at another URL, set a dedicated key named
`POWERKIT_AIQUOTAS_<ENDPOINT>_KEY`, where `<ENDPOINT>` is the option name
without `_url`, in upper case:

```bash
set -g @powerkit_plugin_aiquotas_deepseek_balance_url "https://proxy.example/quota"
export POWERKIT_AIQUOTAS_DEEPSEEK_BALANCE_KEY="..."   # used only for that URL
```

Without that key, or with an `http://` URL, the provider shows as unconfigured
and no request is made. Anthropic and OpenAI cost reports always use daily
buckets. When `max_pages` stops a report that still has more pages, the records
collected so far are kept and the plugin shows a partial (degraded) state.

### OpenAI Plus/Pro Quota

When the Codex CLI OAuth file exists at `~/.codex/auth.json`, the `openai`
provider can read its OAuth access token and account ID directly from that file
and query the ChatGPT quota endpoint. Enable it explicitly:

```bash
set -g @powerkit_plugin_aiquotas_openai_source "codex"
```

This reports the primary remaining quota for ChatGPT Plus or Pro and does not
depend on OpenCode being installed.

No API key is required for this mode. The default `api` source uses
`OPENAI_ADMIN_KEY` or `OPENAI_API_KEY` and reports OpenAI API usage and costs.
An API key alone cannot expose the quota of a ChatGPT Plus or Pro subscription.

## Display

Compact output shows one summary per configured provider. Quota records display the relevant used/limit and remaining percentage; balance records display the monetary amount and currency.

Examples:

```text
Claude 20% left | OpenAI 5.2 USD | MiniMax 67/84% left
Claude 800/1000 (20% left)
Qwen 40/50% left | Kimi 40/65% left
```

Use the compact-content profile to keep every provider visible while reducing
the text width:

```bash
set -g @powerkit_plugin_aiquotas_compact_content "true"
set -g @powerkit_plugin_aiquotas_separator "|"
```

```text
ZA 100%|DS $12.99|MM 100/80%|QM 40/50%|KM 40/65%
```

Detailed output adds metric, model, and reset-window context where the provider returns it:

```bash
set -g @powerkit_plugin_aiquotas_format "detailed"
```

The default icon is the Nerd Font brain glyph (`nf-fa-brain`).

## States and Health

| Condition | State | Health |
|-----------|-------|--------|
| At least one provider returns data | `active` | `ok`, `warning`, or `error` based on quota consumption and provider outcomes |
| Some providers fail while others return data | `degraded` | Worst available health |
| All configured providers fail | `failed` | `error` |
| No usable provider data | `inactive` | N/A |

Only quota records with a valid limit and time window use the warning and critical thresholds. Monetary balances, spending records, and raw token usage do not trigger quota threshold health.

## Related

- [Plugins](Plugins)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)
