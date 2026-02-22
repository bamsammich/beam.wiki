# CLI Reference

```
beam [flags] <source>... <destination>
```

beam accepts one or more source paths and a single destination. Sources can be local paths, SSH remote paths (`user@host:path`), or beam protocol URLs (`beam://host:port/path`).

## Behavior Flags

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--recursive` | `-r` | `false` | Copy directories recursively |
| `--archive` | `-a` | `false` | Archive mode — recursive + preserve permissions, timestamps, xattrs, hardlinks |
| `--delete` | | `false` | Delete destination files not present in source |
| `--dry-run` | | `false` | Show what would be transferred without writing |
| `--verify` | | `false` | BLAKE3 checksum verification after copy |
| `--no-times` | | `false` | Don't preserve mtime (disables skip detection on re-runs) |
| `--partial` | | `false` | Keep partial files on interrupt for resume |

## Performance Flags

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--workers` | `-n` | auto | Number of copy workers (default: `min(NumCPU*2, 32)`) |
| `--chunk-threshold` | | `256MB` | Split files larger than this into chunks for multi-worker transfer |
| `--bwlimit` | | | Bandwidth limit (e.g. `100M`, `1G`) |
| `--benchmark` | | `false` | Measure throughput before copy and auto-tune workers |
| `--iouring` | | `false` | Use io_uring for file copy (Linux 5.1+ only) |

## Filtering Flags

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--exclude` | | | Exclude files matching glob pattern (repeatable) |
| `--include` | | | Include override for excluded pattern (repeatable) |
| `--filter` | | | Read filter rules from file |
| `--min-size` | | | Skip files smaller than SIZE (e.g. `1M`, `100K`) |
| `--max-size` | | | Skip files larger than SIZE (e.g. `1G`, `500M`) |

## Output Flags

| Flag | Short | Default | Description |
|------|-------|---------|-------------|
| `--tui` | | `false` | Full-screen TUI (Bubble Tea) for large transfers |
| `--feed` | | `false` | Force per-file feed output even above rate-view threshold |
| `--rate` | | `false` | Force rate-view output (suppress per-file lines) |
| `--no-progress` | | `false` | Disable progress display |
| `--quiet` | `-q` | `false` | Suppress all output except errors |
| `--verbose` | `-v` | `false` | Increase verbosity (show skipped files, checksum results) |
| `--log` | | | Write structured JSON log to FILE in addition to terminal output |

## SSH Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--ssh-key` | auto-detect | SSH private key file |
| `--ssh-port` | `22` | SSH port |

## Remote / Protocol Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--delta` | `true` | Use delta transfer for remote copies |
| `--no-delta` | `false` | Disable delta transfer |
| `--beam-token` | | Authentication token for `beam://` connections |

## Other Flags

| Flag | Description |
|------|-------------|
| `--version` | Print version and exit |

## Subcommands

### `beam daemon`

Run a beam protocol daemon that serves files over the beam binary protocol.

```
beam daemon [flags]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--listen` | `:9876` | Listen address (host:port) |
| `--root` | `/` | Root directory to serve |
| `--token` | auto-generated | Authentication token |
| `--tls-cert` | | Path to TLS certificate file |
| `--tls-key` | | Path to TLS private key file |

The daemon generates a self-signed TLS certificate by default. It auto-generates a random bearer token and writes it (along with the listen port) to `~/.config/beam/daemon.toml` for auto-discovery by beam clients connecting over SSH.

### `beam gen-docs`

Generate man pages or markdown documentation.

```
beam gen-docs [flags]
```

| Flag | Default | Description |
|------|---------|-------------|
| `--dir` | `docs` | Output directory |
| `--format` | `man` | Output format (`man` or `markdown`) |

This is a hidden command intended for packaging and CI. Example:

```bash
beam gen-docs --format man --dir /usr/share/man/man1
```
