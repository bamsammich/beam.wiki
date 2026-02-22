# TUI Guide

beam includes a full-screen terminal UI built with [Bubble Tea](https://github.com/charmbracelet/bubbletea), activated with the `--tui` flag. It's designed for large or long-running transfers where you want a dashboard.

```bash
beam -a --tui /archive /mnt/nas/archive
```

> If stdout is not a TTY, `--tui` falls back to inline output with a warning.

## Views

### Feed View (default)

The feed view shows three sections:

1. **In-flight** — files currently being transferred, each with an inline progress bar
2. **Recently completed** — last N completed files (N scales with terminal height)
3. **Errors** — all errors, pinned at the bottom and never scroll off

A header bar shows: bytes transferred/total, files done/total, ETA, and worker count.

### Rate View (press `r`)

The rate view is optimized for workloads with many small files:

- Large throughput number (current MB/s or GB/s)
- 60-second sparkline bar chart (full terminal width)
- Files/sec and bytes/sec counters
- Worker grid — one colored square per worker:
  - **Blue** = busy
  - **Dim** = idle
  - **Yellow** = stalled

Press `r` again to switch back to feed view.

## Keybinds

| Key | Action |
|-----|--------|
| `r` | Toggle between feed view and rate view |
| `p` | Pause / resume the transfer |
| `+` | Increase worker count |
| `-` | Decrease worker count |
| `v` | Toggle post-copy verification |
| `e` | Jump to errors panel |
| `q` | Quit the TUI (cancels in-flight transfers) |

## Worker Adjustment

Use `+` and `-` to adjust the number of workers in real-time. This is useful for tuning throughput on the fly — for example, reducing workers if the destination disk can't keep up, or increasing them for high-IOPS SSDs.

The current worker count and utilization are visible in both the feed view header and the rate view worker grid.

## Theme

The TUI uses the [Catppuccin Mocha](https://github.com/catppuccin/catppuccin) color palette:

| Color | Hex | Usage |
|-------|-----|-------|
| Green | `#a6e3a1` | Completed files, success |
| Blue | `#89b4fa` | Active transfers, busy workers |
| Yellow | `#f9e2af` | Warnings, stalled workers |
| Red | `#f38ba8` | Errors |
| Teal | `#94e2d5` | Accents |
| Mauve | `#cba6f7` | Highlights |

Theme colors can be customized via `$XDG_CONFIG_HOME/beam/config.toml`:

```toml
[theme]
green = "#a6e3a1"
blue = "#89b4fa"
yellow = "#f9e2af"
red = "#f38ba8"
```
