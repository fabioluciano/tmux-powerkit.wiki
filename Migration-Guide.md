# Migration Guide

This guide helps you migrate from `tmux-tokyo-night` to `tmux-powerkit`.

## Overview

The project has been renamed from `tmux-tokyo-night` to `tmux-powerkit` to better reflect its capabilities as a modular, theme-agnostic status bar framework.

**Key Changes:**
- Repository renamed: `fabioluciano/tmux-tokyo-night` → `fabioluciano/tmux-powerkit`
- Option prefix renamed: `@theme_*` → `@powerkit_*`
- Theme system redesigned: Now supports multiple themes with semantic colors
- Plugin system refactored: Simplified architecture with DRY defaults

## Quick Migration

### 1. Update Plugin Reference

**Before:**
```bash
set -g @plugin 'fabioluciano/tmux-tokyo-night'
```

**After:**
```bash
set -g @plugin 'fabioluciano/tmux-powerkit'
```

### 2. Update Option Names

Replace all `@theme_` prefixes with `@powerkit_`:

| Old Option | New Option |
|------------|------------|
| `@powerkit_theme_variant` | `@powerkit_theme_variant` |
| `@powerkit_plugins` | `@powerkit_plugins` |
| `@powerkit_transparent` | `@powerkit_transparent` |
| `@powerkit_left_separator` | `@powerkit_left_separator` |
| `@powerkit_right_separator` | `@powerkit_right_separator` |
| `@powerkit_session_icon` | `@powerkit_session_icon` |
| `@powerkit_plugin_<name>_*` | `@powerkit_plugin_<name>_*` |

### 3. Update Theme Configuration

**Before:**
```bash
set -g @powerkit_theme_variant 'night'
```

**After:**
```bash
set -g @powerkit_theme 'tokyo-night'
set -g @powerkit_theme_variant 'night'
```

The new system separates theme family from variant, allowing for multiple themes:
- `tokyo-night`: night, storm, moon, day
- `kiribyte`: dark

## Complete Migration Examples

### Basic Configuration

**Before (tmux-tokyo-night):**
```bash
set -g @plugin 'fabioluciano/tmux-tokyo-night'
set -g @powerkit_theme_variant 'night'
set -g @powerkit_plugins 'datetime,battery,cpu,memory'
set -g @powerkit_session_icon 'auto'
```

**After (tmux-powerkit):**
```bash
set -g @plugin 'fabioluciano/tmux-powerkit'
set -g @powerkit_theme 'tokyo-night'
set -g @powerkit_theme_variant 'night'
set -g @powerkit_plugins 'datetime,battery,cpu,memory'
set -g @powerkit_session_icon 'auto'
```

### Plugin Configuration

**Before:**
```bash
set -g @powerkit_plugin_cpu_icon ''
set -g @powerkit_plugin_cpu_accent_color 'error'
set -g @powerkit_plugin_battery_warning_threshold '50'
```

**After:**
```bash
set -g @powerkit_plugin_cpu_icon ''
set -g @powerkit_plugin_cpu_accent_color 'error'  # Use semantic color names
set -g @powerkit_plugin_battery_warning_threshold '50'
```

### Transparent Mode

**Before:**
```bash
set -g @powerkit_transparent 'true'
```

**After:**
```bash
set -g @powerkit_transparent 'true'
```

## Option Name Mapping

### Core Options

| Old Name | New Name |
|----------|----------|
| `@powerkit_theme_variant` | `@powerkit_theme_variant` |
| `@powerkit_plugins` | `@powerkit_plugins` |
| `@powerkit_disable_plugins` | `@powerkit_disable_plugins` |
| `@powerkit_transparent` | `@powerkit_transparent` |
| `@powerkit_bar_layout` | `@powerkit_bar_layout` |

### Separators

| Old Name | New Name |
|----------|----------|
| `@powerkit_left_separator` | `@powerkit_left_separator` |
| `@powerkit_right_separator` | `@powerkit_right_separator` |
| `@powerkit_left_separator_inverse` | `@powerkit_left_separator_inverse` |
| `@powerkit_right_separator_inverse` | `@powerkit_right_separator_inverse` |

### Session & Window

| Old Name | New Name |
|----------|----------|
| `@powerkit_session_icon` | `@powerkit_session_icon` |
| `@powerkit_active_window_icon` | `@powerkit_active_window_icon` |
| `@powerkit_inactive_window_icon` | `@powerkit_inactive_window_icon` |
| `@powerkit_zoomed_window_icon` | `@powerkit_zoomed_window_icon` |
| `@powerkit_active_window_title` | `@powerkit_active_window_title` |
| `@powerkit_inactive_window_title` | `@powerkit_inactive_window_title` |

### Helper Keybindings

| Old Name | New Name |
|----------|----------|
| `@powerkit_helper_key` | `@powerkit_helper_key` |
| `@powerkit_keybindings_key` | `@powerkit_keybindings_key` |
| `@powerkit_options_key` | `@powerkit_options_key` |

### Plugin Options

All plugin options follow the pattern:
- Old: `@powerkit_plugin_<name>_<option>`
- New: `@powerkit_plugin_<name>_<option>`

## Semantic Colors

The new version uses semantic color names that work across all themes:

| Old (hardcoded) | New (semantic) |
|-----------------|----------------|
| `secondary` | `secondary` |
| `active` | `active` |
| `error` | `error` |
| `error-strong` | `error-strong` |
| `warning-strong` | `warning` |
| `warning` | `warning-strong` |
| `success` | `success` |

**Available semantic colors:**
- `primary`, `secondary`, `accent`
- `success`, `warning`, `error`, `info`
- `active`, `disabled`, `hover`, `focus`
- `background`, `surface`, `overlay`
- `text`, `text-muted`, `text-disabled`
- `border`, `border-subtle`, `border-strong`

## Cache Location

The cache directory has been renamed:

- Old: `~/.cache/tmux-powerkit/`
- New: `~/.cache/tmux-powerkit/`

You can safely delete the old cache directory:
```bash
rm -rf ~/.cache/tmux-powerkit/
```

## Script Migration

If you have scripts that interact with the theme:

1. Update the entry point:
   - Old: `tmux-tokyo-night.tmux`
   - New: `tmux-powerkit.tmux`

2. Update internal paths:
   - Old: `src/palletes/*.sh`
   - New: `src/themes/<theme>/<variant>.sh`

## Troubleshooting

### Theme Not Loading

If you see the wrong colors after migration:

1. Ensure both `@powerkit_theme` and `@powerkit_theme_variant` are set
2. Check theme exists: `tokyo-night` or `kiribyte`
3. Check variant exists for the theme

### Plugins Not Appearing

1. Verify `@powerkit_plugins` is set (not `@powerkit_plugins`)
2. Clear cache: Press `prefix + Q`
3. Reload tmux: `tmux source ~/.tmux.conf`

### Colors Look Wrong

1. Use semantic color names instead of palette-specific names
2. Check your theme supports the semantic color
3. Verify `get_powerkit_color()` is resolving correctly

## Need Help?

If you encounter issues:

1. Check the [Troubleshooting](Troubleshooting) guide
2. Open an issue on [GitHub](https://github.com/fabioluciano/tmux-powerkit/issues)
3. Include your tmux.conf configuration in the issue
