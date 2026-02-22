# beam

**Fast, parallel file copy with delta sync and a beautiful CLI**

beam is a modern file copy tool written in Go that replaces `cp` and `rsync` with parallel workers, kernel-level copy offload, delta sync over the network, and beautiful terminal output.

## Documentation

- **[CLI Reference](CLI-Reference)** — all flags organized by category, daemon and gen-docs subcommands
- **[Remote Transfers](Remote-Transfers)** — SFTP setup, beam protocol daemon, `beam://` URLs, delta transfer
- **[TUI Guide](TUI-Guide)** — full-screen mode, keybinds, feed vs rate view, worker adjustment
- **[Filtering and Delete](Filtering-and-Delete)** — `--exclude`/`--include` patterns, filter files, size filters, `--delete`
- **[Architecture](Architecture)** — engine pipeline, transport abstraction, platform fast paths, protocol wire format

## Quick Links

- [GitHub Repository](https://github.com/bamsammich/beam)
- [Releases](https://github.com/bamsammich/beam/releases)
- [Issues](https://github.com/bamsammich/beam/issues)
