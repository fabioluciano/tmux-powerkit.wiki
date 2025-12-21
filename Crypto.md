# Crypto Plugin

Display cryptocurrency prices in your tmux status bar using the CoinGecko API.

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `curl` | Yes | HTTP client for API requests |
| `jq` | Yes | JSON processor for parsing API responses |

## Basic Usage

```bash
set -g @powerkit_plugins 'crypto'
set -g @powerkit_plugin_crypto_coins 'BTC,ETH'
```

## Configuration Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_crypto_icon` | `` | Plugin icon |
| `@powerkit_plugin_crypto_coins` | `BTC,ETH` | Comma-separated coin symbols |
| `@powerkit_plugin_crypto_currency` | `USD` | Display currency |
| `@powerkit_plugin_crypto_format` | `short` | Price format (short/full) |
| `@powerkit_plugin_crypto_api` | `coingecko` | API provider |
| `@powerkit_plugin_crypto_api_key` | `` | API key (if required) |
| `@powerkit_plugin_crypto_show_change` | `false` | Show 24h change |
| `@powerkit_plugin_crypto_separator` | ` | ` | Separator between coins |
| `@powerkit_plugin_crypto_cache_ttl` | `300` | Cache time in seconds |

## Supported Coins

The plugin supports all CoinGecko-listed cryptocurrencies. Common symbols with special display characters:

| Symbol | Name | Display |
|--------|------|---------|
| `BTC` | Bitcoin | ₿ |
| `ETH` | Ethereum | Ξ |
| `SOL` | Solana | ◎ |
| `ADA` | Cardano | $ |
| `DOT` | Polkadot | $ |
| `DOGE` | Dogecoin | $ |
| `XRP` | Ripple | $ |
| `LTC` | Litecoin | $ |
| `LINK` | Chainlink | $ |
| `MATIC` | Polygon | $ |
| `AVAX` | Avalanche | $ |
| `UNI` | Uniswap | $ |
| `ATOM` | Cosmos | $ |
| `BNB` | BNB | $ |

## Configuration Examples

### Multiple Coins

```bash
set -g @powerkit_plugin_crypto_coins 'BTC,ETH,SOL,ADA'
```

### Show 24h Change

```bash
set -g @powerkit_plugin_crypto_show_change 'true'
# Output: ₿45.2k +2.3% | Ξ2.5k -1.2%
```

### Different Currency

```bash
set -g @powerkit_plugin_crypto_currency 'EUR'
# or
set -g @powerkit_plugin_crypto_currency 'BRL'
```

### Full Price Format

```bash
set -g @powerkit_plugin_crypto_format 'full'
# Output: ₿45,123.45 instead of ₿45.1k
```

### Custom Separator

```bash
set -g @powerkit_plugin_crypto_separator ' · '
# Output: ₿45.2k · Ξ2.5k
```

### Faster Updates

```bash
# Update every minute (be mindful of API rate limits)
set -g @powerkit_plugin_crypto_cache_ttl '60'
```

## Display Formats

### Short Format (default)
- Prices under 1,000: `45`
- Prices 1,000-999,999: `45.2k`
- Prices 1,000,000+: `1.2M`

### Full Format
- All prices with 2 decimal places: `45,123.45`

## Dependencies

| Dependency | Required | Purpose |
|------------|----------|---------|
| `curl` | Yes | API requests |
| `jq` | Yes | JSON parsing |

## API Information

### CoinGecko (Default)
- **Free tier**: No API key required
- **Rate limit**: ~10-50 calls/minute
- **Recommended cache TTL**: 300 seconds (5 minutes)

## Platform Support

| Platform | Support |
|----------|---------|
| Linux | ✅ |
| macOS | ✅ |
| WSL | ✅ |

## Example Output

```
# Short format with change
₿45.2k +2.3% | Ξ2.5k -1.2%

# Short format without change
₿45.2k | Ξ2.5k

# Full format
₿45,123.45 | Ξ2,534.67
```

## All Options

| Option | Default | Description |
|--------|---------|-------------|
| `icon` | `` | Plugin icon |
| `coins` | `BTC,ETH` | Coin symbols to track |
| `currency` | `USD` | Display currency |
| `format` | `short` | Price format |
| `api` | `coingecko` | API provider |
| `api_key` | `` | API key (optional) |
| `show_change` | `false` | Show 24h change |
| `separator` | ` | ` | Coin separator |
| `cache_ttl` | `300` | Cache seconds |
