# Bash Compatibility

PowerKit requires **Bash 5.2+** as of January 2026. This document explains
why, what's used, and how to handle platform-specific issues.

## Why 5.2?

PowerKit was originally developed against Bash 5.0 and documented as "5.0+".
After two refactor sprints (see the Sprint 1–3 plan in `.beads/`), we bumped
the minimum to 5.2 to use:

| Feature | First Bash | Where in PowerKit |
|---|---|---|
| `$EPOCHSECONDS` / `$EPOCHREALTIME` | 5.0 | `src/core/cache.sh:30`, `src/core/logger.sh`, helpers |
| `${var,,}` / `${var^^}` | 4.0 | `src/utils/strings.sh`, plugins |
| `declare -A` (associative arrays) | 4.0 | Almost every module |
| `declare -n` (namerefs) | 4.3 | `src/utils/strings.sh`, contracts |
| `assoc_expand_once` | 5.1 | `src/core/bootstrap.sh:38` |
| `[[ -v arr[key] ]]` | 4.3 | `src/core/cache.sh:65` |
| `printf -v var` | 3.1 | Hot path refactor (`printf -v` everywhere) |

5.2 is required specifically for `assoc_expand_once` (5.1) plus everything
5.0/5.1 already provides. We chose 5.2 because it is the bash shipped
by current LTS Linux distros (Ubuntu 24.04 LTS, Debian 12, Fedora 40+) and
by Homebrew on macOS.

## Platform availability (as of 2026)

| Platform | Default bash | 5.3+ available? |
|---|---|---|
| macOS Apple (`/bin/bash`) | 3.2.57 | NO — install via `brew install bash` |
| macOS Homebrew (`/opt/homebrew/bin/bash` / `/usr/local/bin/bash`) | 5.2+ | YES |
| Ubuntu 22.04 LTS | 5.1 | NO (out of support) |
| Ubuntu 24.04 LTS | 5.2 | YES |
| Debian 12 (bookworm) | 5.2 | YES |
| Debian 13 (trixie) | 5.2+ | YES |
| Fedora 40+ | 5.2+ | YES |
| Arch Linux | 5.2+ (rolling) | YES |
| Alpine 3.20+ | 5.2+ | YES |

## Verifying your bash

```bash
bash --version
```

Must report 5.2 or later. On macOS, confirm you use Homebrew's bash:

```bash
which bash
# macOS Homebrew: /opt/homebrew/bin/bash
# Linux distro:   /usr/bin/bash
```

## What happens if bash is too old?

`tmux-powerkit.tmux` checks bash version at load time and exits with a
clear message:

```text
PowerKit requires Bash 5.2+, you have 5.1.0(1)-release
Install: brew install bash (macOS) or use distro bash 5.2+ (Linux)
```

## Migrating a 5.1-only system

If you are running Ubuntu 22.04 LTS (already out of standard support) or
another distribution that still ships bash 5.1:

1. **Compile bash 5.2 from source** (works, takes ~3 minutes):
   ```bash
   wget https://ftp.gnu.org/gnu/bash/bash-5.2.tar.gz
   tar -xzf bash-5.2.tar.gz
   cd bash-5.2
   ./configure --prefix=$HOME/.local
   make -j$(nproc) install
   ```
   Then point PowerKit at it via `tmux-powerkit.tmux` shebang or `PATH`.

2. **Use a version manager**:
   ```bash
   # mise (https://mise.jdx.dev)
   mise use bash@5.2
   ```

## Breaking changes between bash versions

PowerKit notes the following bash behavior changes that could matter for
plugin authors:

| Bash | Change | Impact on PowerKit |
|---|---|---|
| 4.4 | `${var//pattern/}` performance improvements | None — already used |
| 5.0 | `$EPOCHSECONDS` / `$EPOCHREALTIME` builtins | Used for hot-path timestamps |
| 5.1 | `assoc_expand_once` | Enabled in `bootstrap.sh:38` |
| 5.2 | `wait -n`, faster arithmetic | Not yet used |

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