# macOS Native Binaries

PowerKit includes native macOS binaries for efficient metric collection. These binaries use Apple's private frameworks and APIs to gather system information that would be slow or impossible to obtain through shell commands.

## Overview

| Binary | Plugin | Framework | Purpose |
|--------|--------|-----------|---------|
| `powerkit-temperature` | [temperature](PluginTemperature) | IOKit | CPU/GPU temperature via SMC |
| `powerkit-gpu` | [gpu](PluginGpu) | IOKit | GPU utilization metrics |
| `powerkit-microphone` | [microphone](PluginMicrophone) | CoreAudio | Microphone mute status |
| `powerkit-nowplaying` | [nowplaying](PluginNowplaying) | ScriptingBridge | Now playing media info |

## Why Native Binaries?

Shell-based approaches for these metrics have significant limitations on macOS:

| Metric | Shell Approach | Problems | Native Solution |
|--------|---------------|----------|-----------------|
| Temperature | `osx-cpu-temp` | Requires third-party install, slow | Direct SMC access via IOKit |
| GPU | `ioreg` parsing | Complex, unreliable for M-series | Direct IOKit queries |
| Microphone | `osascript` | Slow AppleScript execution | CoreAudio API |
| Now Playing | `osascript` | Slow, requires app-specific scripts | ScriptingBridge |

## Installation

### Pre-built Binaries

Pre-built binaries are included in the `bin/macos/` directory. They should work on:
- macOS 10.15 (Catalina) and later
- Both Intel (x86_64) and Apple Silicon (arm64)

### Building from Source

If you need to rebuild the binaries:

```bash
cd ~/.tmux/plugins/tmux-powerkit/bin/macos

# Build all binaries
make all

# Build specific binary
make powerkit-temperature
make powerkit-gpu
make powerkit-microphone
make powerkit-nowplaying

# Clean build artifacts
make clean
```

### Build Requirements

- Xcode Command Line Tools
- macOS SDK 10.15+

```bash
# Install Xcode Command Line Tools
xcode-select --install
```

---

## Binary Details

### powerkit-temperature

Reads CPU and GPU temperatures from the System Management Controller (SMC).

**Source:** `bin/macos/powerkit-temperature.m`

**Frameworks:**
- Foundation
- IOKit

**Usage:**
```bash
./powerkit-temperature [source]
```

**Arguments:**
| Argument | Description |
|----------|-------------|
| (none) | Auto-detect highest CPU temperature |
| `cpu` | CPU cluster temperature |
| `gpu` | GPU temperature |
| `auto` | Same as no argument |

**Output:**
```
45.2
```

**SMC Keys:**

| Chip Type | CPU Key | GPU Key |
|-----------|---------|---------|
| Apple Silicon (M1/M2/M3) | `Tp0f` | `Tg0j` |
| Intel | `TC0P` | `TG0D` |

**Example:**
```bash
# Auto-detect
./powerkit-temperature
# Output: 48.5

# CPU specific
./powerkit-temperature cpu
# Output: 52.1

# GPU specific
./powerkit-temperature gpu
# Output: 45.8
```

---

### powerkit-gpu

Reads GPU utilization metrics using IOKit.

**Source:** `bin/macos/powerkit-gpu.m`

**Frameworks:**
- Foundation
- IOKit

**Usage:**
```bash
./powerkit-gpu
```

**Output:**
```
Device Utilization %:42
```

**Notes:**
- Works with both integrated and discrete GPUs
- On Apple Silicon, reports unified GPU utilization
- On Intel Macs with discrete GPU, reports discrete GPU when active

**Example:**
```bash
./powerkit-gpu
# Output: Device Utilization %:42
```

---

### powerkit-microphone

Detects microphone mute status using CoreAudio.

**Source:** `bin/macos/powerkit-microphone.m`

**Frameworks:**
- Foundation
- CoreAudio
- AudioToolbox

**Usage:**
```bash
./powerkit-microphone
```

**Output:**
```
muted
```
or
```
unmuted
```

**Notes:**
- Checks the system-wide default input device
- Returns "muted" if input volume is 0 or mute is enabled
- Returns "unmuted" otherwise

**Example:**
```bash
./powerkit-microphone
# Output: unmuted
```

---

### powerkit-nowplaying

Gets currently playing media information using ScriptingBridge.

**Source:** `bin/macos/powerkit-nowplaying.m`

**Frameworks:**
- Foundation
- ScriptingBridge

**Usage:**
```bash
./powerkit-nowplaying
```

**Output:**
```
artist|||track|||album
```

Fields are separated by `|||` delimiter.

**Supported Applications:**
- Apple Music
- Spotify
- Other apps that support macOS Media Player APIs

**Notes:**
- Returns empty fields if no media is playing
- Handles special characters in track/artist names
- Falls back gracefully if music apps aren't running

**Example:**
```bash
./powerkit-nowplaying
# Output: The Beatles|||Hey Jude|||Past Masters

# No music playing:
# Output: ||||||
```

---

## Fallback Behavior

Each plugin has fallback behavior when native binaries are unavailable:

| Plugin | Fallback Method |
|--------|-----------------|
| temperature | `osx-cpu-temp`, `iStats` |
| gpu | `ioreg` parsing |
| microphone | `osascript` AppleScript |
| nowplaying | `osascript` AppleScript |

The plugins automatically detect and use the best available method.

---

## Troubleshooting

### Binary Not Executable

```bash
chmod +x ~/.tmux/plugins/tmux-powerkit/bin/macos/powerkit-*
```

### Binary Crashes

1. Check macOS version compatibility
2. Rebuild from source:
   ```bash
   cd ~/.tmux/plugins/tmux-powerkit/bin/macos
   make clean && make all
   ```

### Permission Denied

Some binaries may require additional permissions:

1. **Temperature:** May need Full Disk Access on some systems
2. **Microphone:** May trigger microphone access prompt

### Wrong Architecture

If you see "bad CPU type" errors:

```bash
# Check binary architecture
file ~/.tmux/plugins/tmux-powerkit/bin/macos/powerkit-temperature

# Rebuild for your architecture
cd ~/.tmux/plugins/tmux-powerkit/bin/macos
make clean && make all
```

### SMC Access Issues (Temperature)

On some systems, SMC access may be restricted:

1. Check System Integrity Protection (SIP) status:
   ```bash
   csrutil status
   ```

2. The binary uses documented IOKit APIs and should work with SIP enabled

---

## Security Considerations

### Code Signing

The pre-built binaries are unsigned. macOS Gatekeeper may block them on first run:

1. Right-click the binary and select "Open"
2. Or allow in System Preferences → Security & Privacy

### Source Code Review

All source code is available in `bin/macos/` for review:
- `powerkit-temperature.m`
- `powerkit-gpu.m`
- `powerkit-microphone.m`
- `powerkit-nowplaying.m`

### Building Your Own

For maximum security, build the binaries yourself:

```bash
cd ~/.tmux/plugins/tmux-powerkit/bin/macos
make clean && make all
```

---

## Development

### Adding New Binaries

1. Create source file in `bin/macos/`:
   ```objective-c
   // powerkit-example.m
   #import <Foundation/Foundation.h>

   int main(int argc, char *argv[]) {
       @autoreleasepool {
           // Your code here
           printf("result\n");
       }
       return 0;
   }
   ```

2. Add to Makefile:
   ```makefile
   powerkit-example: powerkit-example.m
   	$(CC) $(CFLAGS) -framework Foundation -o $@ $<
   ```

3. Build:
   ```bash
   make powerkit-example
   ```

### Testing

```bash
# Test each binary
./powerkit-temperature
./powerkit-gpu
./powerkit-microphone
./powerkit-nowplaying
```

---

## Related

- [PluginTemperature](PluginTemperature) - Temperature monitoring
- [PluginGpu](PluginGpu) - GPU utilization
- [PluginMicrophone](PluginMicrophone) - Microphone status
- [PluginNowplaying](PluginNowplaying) - Now playing media
- [Troubleshooting](Troubleshooting) - General troubleshooting
