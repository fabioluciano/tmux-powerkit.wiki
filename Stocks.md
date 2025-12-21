# Stocks Plugin

Display stock prices in your tmux status bar using the Yahoo Finance API.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `curl` | Yes | HTTP client for API requests |
| `jq` | Yes | JSON processor for parsing API responses |

## Basic Usage

```bash
set -g @powerkit_plugins 'stocks'
set -g @powerkit_plugin_stocks_symbols 'AAPL,GOOGL,MSFT'
```

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_stocks_icon` | `` | Plugin icon |
| `@powerkit_plugin_stocks_symbols` | `` | Comma-separated stock symbols |
| `@powerkit_plugin_stocks_format` | `short` | Price format (short/full) |
| `@powerkit_plugin_stocks_show_change` | `true` | Show daily change |
| `@powerkit_plugin_stocks_up_color` | `success` | Color when stocks are up |
| `@powerkit_plugin_stocks_down_color` | `error` | Color when stocks are down |
| `@powerkit_plugin_stocks_separator` | ` | ` | Separator between stocks |
| `@powerkit_plugin_stocks_cache_ttl` | `300` | Cache time in seconds |

## Configuration Examples

### Track Multiple Stocks

```bash
set -g @powerkit_plugin_stocks_symbols 'AAPL,GOOGL,MSFT,AMZN,NVDA'
```

### Full Price Format

```bash
set -g @powerkit_plugin_stocks_format 'full'
# Output: AAPL $185.23 instead of AAPL 185
```

### Hide Daily Change

```bash
set -g @powerkit_plugin_stocks_show_change 'false'
# Output: AAPL 185 instead of AAPL 185 ↑2.3%
```

### Custom Colors

```bash
set -g @powerkit_plugin_stocks_up_color 'success'
set -g @powerkit_plugin_stocks_down_color 'error'
```

### Custom Separator

```bash
set -g @powerkit_plugin_stocks_separator ' · '
# Output: AAPL 185 ↑2.3% · GOOGL 142 ↓0.5%
```

### Faster Updates

```bash
# Update every minute
set -g @powerkit_plugin_stocks_cache_ttl '60'
```

## Display Formats

### Short Format (default)
- Prices under 1,000: `185.23` → `185`
- Prices 1,000+: `1,234.56` → `1234`

### Full Format
- All prices with 2 decimals and $ prefix: `$185.23`

## Change Indicators

The plugin shows price movement with directional arrows:

| Indicator | Meaning |
|-----------|---------|
| `↑` | Price is up |
| `↓` | Price is down |
| `→` | Price unchanged |

## Color Behavior

The plugin accent color changes based on market movement:
- **Up (`↑`)**: Uses `up_color` (default: success/green)
- **Down (`↓`)**: Uses `down_color` (default: error/red)
- **Unchanged**: Uses default accent color

## Dependencies

| Dependency | Required | Purpose |
|------------|----------|---------|
| `curl` | Yes | API requests |
| `jq` | Yes | JSON parsing |
| `bc` | Optional | Price calculations |

## API Information

### Yahoo Finance (Default)
- **Free tier**: No API key required
- **Data**: Real-time during market hours
- **Recommended cache TTL**: 300 seconds (5 minutes)

## Platform Support

| Platform | Support |
|----------|---------|
| Linux | ✅ |
| macOS | ✅ |
| WSL | ✅ |

## Example Output

```
# Short format with change (default)
AAPL 185 ↑2.3% | GOOGL 142 ↓0.5%

# Short format without change
AAPL 185 | GOOGL 142

# Full format with change
AAPL $185.23 ↑2.3% | GOOGL $142.56 ↓0.5%
```

## Supported Symbols

Any valid stock symbol on Yahoo Finance is supported, including:
- US stocks: `AAPL`, `GOOGL`, `MSFT`, `AMZN`, `NVDA`, `TSLA`
- ETFs: `SPY`, `QQQ`, `VOO`
- International: Append exchange suffix (e.g., `VALE3.SA` for B3 Brazil)
- Crypto on Yahoo: `BTC-USD`, `ETH-USD`

## All Options

| Option | Default | Description |
|--------|---------|-------------|
| `icon` | `` | Plugin icon |
| `symbols` | `` | Stock symbols to track |
| `format` | `short` | Price format |
| `show_change` | `true` | Show daily change |
| `up_color` | `success` | Color when up |
| `down_color` | `error` | Color when down |
| `separator` | ` | ` | Stock separator |
| `cache_ttl` | `300` | Cache seconds |
