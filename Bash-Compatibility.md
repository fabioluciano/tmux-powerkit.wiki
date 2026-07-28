# Bash Compatibility

PowerKit requires **Bash 5.3+** as of January 2026. This document explains
why, what's used, and how to handle platform-specific issues.

## Why 5.3?

PowerKit was originally developed against Bash 5.0 and documented as "5.0+".
After two refactor sprints (see the Sprint 1–3 plan in `.beads/`), we bumped
the minimum to 5.3 to use:

| Feature | First Bash | Where in PowerKit |
|---|---|---|
| `$EPOCHSECONDS` / `$EPOCHREALTIME` | 5.0 | `src/core/cache.sh:30`, `src/core/logger.sh`, helpers |
| `${var,,}` / `${var^^}` | 4.0 | `src/utils/strings.sh`, plugins |
| `declare -A` (associative arrays) | 4.0 | Almost every module |
| `declare -n` (namerefs) | 4.3 | `src/utils/strings.sh`, contracts |
| `${arr[@]@K}` (key/value pairs) | **5.3** | `src/core/color_generator.sh:serialize_theme_colors` |
| `[[ -v arr[key] ]]` | 4.3 | `src/core/cache.sh:65` |
| `assoc_expand_once` | 5.1 | `src/core/bootstrap.sh:38` |
| `printf -v var` | 3.1 | Hot path refactor (`printf -v` everywhere) |

5.3 is required specifically for `${arr[@]@K}`. 5.2 would have covered every
other feature. We chose 5.3 because (a) every modern Linux distro and macOS
Homebrew ships it as of January 2026, and (b) it's the current "modern"
baseline.

## Platform availability (as of 2026)

| Platform | Default bash | 5.3+ available? |
|---|---|---|
| macOS Apple (`/bin/bash`) | 3.2.57 | NO — install via `brew install bash` |
| macOS Homebrew (`/opt/homebrew/bin/bash` / `/usr/local/bin/bash`) | 5.3.x | YES |
| Ubuntu 22.04 LTS | 5.1 | NO (out of support) |
| Ubuntu 24.04 LTS | 5.2 | NO (one minor below) |
| Ubuntu 26.04+ | 5.3+ | YES |
| Debian 12 (bookworm) | 5.2 | NO |
| Debian 13 (trixie) | 5.3+ | YES |
| Fedora 41+ | 5.2+ | YES |
| Arch Linux | 5.3+ (rolling) | YES |
| Alpine 3.20+ | 5.2+ | mostly YES |

## Verifying your bash

```bash
bash --version
```

Must report 5.3 or later. On macOS, confirm you use Homebrew's bash:

```bash
which bash
# macOS Homebrew: /opt/homebrew/bin/bash
# Linux distro:   /usr/bin/bash
```

## What happens if bash is too old?

`tmux-powerkit.tmux` checks bash version at load time and exits with a
clear message:

```text
PowerKit requires Bash 5.3+, you have 5.2.0(1)-release
Install: brew install bash (macOS) or use distro bash 5.3+ (Linux)
```

## Migrating a 5.2-only system

If you are running Ubuntu 24.04 LTS or Debian 12 and cannot upgrade:

1. **Compile bash 5.3 from source** (works, takes ~5 minutes):
   ```bash
   wget https://ftp.gnu.org/gnu/bash/bash-5.3.tar.gz
   tar -xzf bash-5.3.tar.gz
   cd bash-5.3
   ./configure --prefix=$HOME/.local
   make -j$(nproc) install
   ```
   Then point PowerKit at it via `tmux-powerkit.tmux` shebang or `PATH`.

2. **Use a version manager**:
   ```bash
   # mise (https://mise.jdx.dev)
   mise use bash@5.3
   ```

3. **Pin to a specific version** of PowerKit that was the last 5.1-compatible
   release (see CHANGELOG.md).

## Breaking changes between bash versions

PowerKit notes the following bash behavior changes that could matter for
plugin authors:

| Bash | Change | Impact on PowerKit |
|---|---|---|
| 4.4 | `${var//pattern/}` performance improvements | None — already used |
| 5.0 | `$EPOCHSECONDS` / `$EPOCHREALTIME` builtins | Used for hot-path timestamps |
| 5.1 | `assoc_expand_once` | Enabled in `bootstrap.sh:38` |
| 5.2 | `wait -n`, faster arithmetic | Not yet used |
| 5.3 | `${arr[@]@K}` / `${var@A}` | Used in `color_generator.sh` |

Plugin authors should NOT rely on:

- Bash 4.0–4.2 features (no namerefs, no `[[ -v ]]`)
- POSIX-only constructs (PowerKit assumes bashisms throughout)

## Testing locally

Run the bash-version gate:

```bash
./tests/test_bash_syntax.sh
```

Run the full test suite:

```bash
./tests/run_all_tests.sh
```

Run the render benchmark to baseline performance:

```bash
./tests/benchmark_render.sh --cycles 100
```

## Related references

- AGENTS.md — project-wide conventions
- `.beads/` — issue tracker including Sprint 1–3 refactor plan
- `src/core/bootstrap.sh` — module load order with `assoc_expand_once` opt-in