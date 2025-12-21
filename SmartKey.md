# SmartKey Plugin

The SmartKey plugin provides visual feedback when your hardware security keys (YubiKey, SoloKeys, Nitrokey, etc.) are waiting for user interaction. This is particularly useful during authentication processes where you need to touch your security key.

## Features

- 🔑 **Multi-Key Support**: Works with YubiKey, SoloKeys, Nitrokey, and other PIV/OpenPGP cards
- 👆 **Touch Detection**: Shows when security keys require physical interaction
- 🎨 **Visual Indicators**: Different icons and colors for active/waiting states
- ⚡ **Performance**: Intelligent caching to minimize system overhead
- 🔧 **Configurable**: Customizable icons, colors, and behavior

## Dependencies

| Dependency | Required | Description |
|------------|----------|-------------|
| `ykman` | Yes | YubiKey Manager command-line tool |

## Configuration

### Basic Setup

Add the SmartKey plugin to your tmux configuration:

```bash
set -g @powerkit_plugins 'smartkey'
```

### Available Options

| Option | Default | Description |
|--------|---------|-------------|
| `@powerkit_plugin_smartkey_icon` | `` | Icon shown when security key is inactive |
| `@powerkit_plugin_smartkey_waiting_icon` | `` | Icon shown when waiting for touch |
| `@powerkit_plugin_smartkey_accent_color` | `secondary` | Accent color for inactive state |
| `@powerkit_plugin_smartkey_accent_color_icon` | `active` | Icon accent color for inactive state |
| `@powerkit_plugin_smartkey_waiting_accent_color` | `error` | Accent color when waiting for interaction |
| `@powerkit_plugin_smartkey_waiting_accent_color_icon` | `error-strong` | Icon accent color when waiting |
| `@powerkit_plugin_smartkey_cache_ttl` | `1` | Cache duration in seconds |
| `@powerkit_plugin_smartkey_show_when_inactive` | `false` | Show when no key is detected |

## Supported Hardware

### Security Keys
- ✅ **YubiKey**: All models (5 Series, 4 Series, NEO, Security Key)
- ✅ **SoloKeys**: Solo 1, Solo 2, SoloKeys Tap
- ✅ **Nitrokey**: Nitrokey Pro, Nitrokey Storage, Nitrokey 3
- ✅ **Generic PIV/PKCS#11**: Any PIV-compatible smart card
- ✅ **OpenPGP Cards**: Generic OpenPGP smart cards

### Protocols Supported
- **PIV (Personal Identity Verification)**: Smart card standard
- **PKCS#11**: Cryptographic token interface standard
- **OpenPGP**: Open-source cryptographic standard
- **FIDO/U2F**: Universal 2nd Factor authentication

## How It Works

The plugin monitors security key activity through multiple detection methods:

### 1. YubiKey Manager (ykman)
- Primary detection method for YubiKeys when available
- Provides most reliable YubiKey status information
- Install with: `brew install ykman` (macOS) or `sudo apt install yubikey-manager` (Linux)

### 2. GPG Agent Monitoring
- Detects security key usage through GPG operations
- Monitors GPG agent status and PIV operations
- Works with all OpenPGP-compatible cards
- Automatic fallback when ykman unavailable

### 3. SSH Agent Integration
- Monitors SSH operations using security keys
- Detects PKCS#11 operations for all supported hardware
- Works with SSH authentication flows

### 4. PIV/PKCS#11 Detection
- Generic smart card detection
- Works with any PIV-compatible device
- Supports SoloKeys, Nitrokey, and other hardware

### 5. System Integration
- Cross-platform compatibility (Linux, macOS)
- Intelligent caching to reduce system overhead
- Configurable refresh intervals

## Detection Methods Details

### Multi-Hardware Detection
```bash
# Detects various security key brands
detect_smartkey_pkcs11() {
    pkcs11-tool --list-slots 2>/dev/null | grep -E "(Yubico|SoloKeys|Nitrokey|OpenPGP|PIV)"
}
```

### YubiKey Specific Detection
```bash
# Checks if YubiKey is waiting for touch
ykman info 2>&1 | grep -q "Touch"
```

### GPG Agent Detection
```bash
# Monitors GPG agent for security key operations
gpg-connect-agent 'scd getinfo card_list' /bye 2>/dev/null
```

### SSH PKCS#11 Detection
```bash
# Detects security keys through SSH agent
ssh-add -l | grep -E "(Yubico|SoloKeys|Nitrokey)"
```

## Performance Optimization

The plugin includes intelligent caching to minimize system overhead:

- **Cache Duration**: 1 second (configurable)
- **Smart Refresh**: Only updates when state changes
- **Minimal Commands**: Uses efficient detection methods
- **Background Processing**: Non-blocking status checks
- **Multi-Method Fallback**: Graceful degradation when tools unavailable

## Troubleshooting

### Security Key Not Detected

1. **Install Required Tools**: 
   - YubiKey: `brew install ykman` or `sudo apt install yubikey-manager`
   - Generic: `sudo apt install opensc-pkcs11` or `brew install opensc`
2. **Check GPG Setup**: Ensure GPG agent is running with smart card support
3. **Verify SSH Configuration**: Check SSH agent security key integration
4. **Test Manual Detection**: Run detection commands to verify connection

### Performance Issues

1. **Adjust Cache TTL**: Increase `@powerkit_plugin_smartkey_cache_ttl`
2. **Disable When Inactive**: Set `@powerkit_plugin_smartkey_show_when_inactive` to `false`
3. **Check System Load**: Monitor CPU usage during security key operations

### Plugin Not Showing

1. **Add to plugins list**: Include `smartkey` in `@powerkit_plugins`
2. **Reload Configuration**: `tmux source-file ~/.tmux.conf`
3. **Check Dependencies**: Verify detection tools are available
4. **Debug Mode**: Enable tmux logging to see plugin output

### Hardware-Specific Issues

#### YubiKey Issues
- Ensure YubiKey Manager is installed and up-to-date
- Check USB connection and device recognition
- Verify PIV/OpenPGP applet is configured

#### SoloKeys Issues
- Install OpenSC for PKCS#11 support: `sudo apt install opensc`
- Ensure SoloKeys is in the correct mode (PIV/FIDO)
- Check USB device permissions

#### Nitrokey Issues
- Install Nitrokey software and dependencies
- Verify OpenPGP or PIV configuration
- Check device firmware version

## Security Considerations

- The plugin only reads security key status information
- No sensitive data is logged or cached
- Detection methods use read-only operations
- System integration follows security best practices
- Multi-hardware support maintains security standards

## Compatibility

### Operating Systems
- ✅ **Linux**: Full support with all detection methods
- ✅ **macOS**: Full support with Homebrew tools
- ❌ **Windows**: Not currently supported

### Hardware Compatibility Matrix

| Hardware | PIV Support | OpenPGP Support | SSH Support | Detection Method |
|----------|------------|----------------|-------------|------------------|
| YubiKey 5 | ✅ | ✅ | ✅ | ykman + GPG + SSH |
| YubiKey 4 | ✅ | ✅ | ✅ | ykman + GPG + SSH |
| SoloKeys | ✅ | ❌ | ✅ | PKCS#11 + SSH |
| Nitrokey Pro | ✅ | ✅ | ✅ | GPG + PKCS#11 |
| Generic PIV | ✅ | Varies | ✅ | PKCS#11 + SSH |

### Required Tools by Hardware

#### YubiKey
- **Preferred**: YubiKey Manager (`ykman`)
- **Alternative**: GPG with YubiKey support
- **Fallback**: SSH agent with PKCS#11

#### SoloKeys
- **Required**: OpenSC (`opensc-pkcs11`)
- **Alternative**: SSH agent integration
- **Optional**: PIV tools

#### Nitrokey
- **Preferred**: GPG with smart card support
- **Alternative**: OpenSC PKCS#11
- **Fallback**: SSH agent

## Examples

### Basic Configuration
```bash
# Enable SmartKey plugin with default settings
set -g @powerkit_plugins 'smartkey'
```

### Custom Styling
```bash
# Custom icons and colors
set -g @powerkit_plugins 'smartkey'
set -g @powerkit_plugin_smartkey_icon ""
set -g @powerkit_plugin_smartkey_waiting_icon ""
set -g @powerkit_plugin_smartkey_accent_color "success"
set -g @powerkit_plugin_smartkey_waiting_accent_color "warning"
```

### Performance Tuning
```bash
# Optimized for performance
set -g @powerkit_plugins 'smartkey'
set -g @powerkit_plugin_smartkey_cache_ttl 2
set -g @powerkit_plugin_smartkey_show_when_inactive false
```

### Hardware-Specific Configuration
```bash
# Configuration for mixed security key environment
set -g @powerkit_plugins 'smartkey,datetime'
set -g @powerkit_plugin_smartkey_icon ""
set -g @powerkit_plugin_smartkey_waiting_icon ""
set -g @powerkit_plugin_smartkey_cache_ttl 1
```