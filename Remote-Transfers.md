# Remote Transfers

beam supports two remote transport mechanisms: **SSH/SFTP** and the **beam protocol**. At most one side of a transfer can be remote.

## SSH/SFTP

Any path in the format `user@host:path` is treated as a remote SSH location.

```bash
# Push local files to remote
beam -a /data user@nas:/backup/data

# Pull remote files to local
beam -a user@nas:/backup/data /local/data
```

### Authentication

beam tries authentication methods in order:

1. **SSH agent** — if `SSH_AUTH_SOCK` is set, keys from the agent are tried first
2. **Key files** — `~/.ssh/id_ed25519`, `~/.ssh/id_rsa`, or a custom path via `--ssh-key`
3. **Password** — interactive password prompt as a fallback

### SSH Options

```bash
# Use a specific key file
beam -a --ssh-key ~/.ssh/nas_key /data user@nas:/backup/data

# Use a non-standard SSH port
beam -a --ssh-port 2222 /data user@nas:/backup/data
```

## Beam Protocol

The beam protocol is a custom binary protocol that is significantly faster than SFTP for large transfers. It uses TLS encryption, stream multiplexing over a single connection, and supports server-side hashing and delta transfer.

### Starting the Daemon

```bash
# Start with default settings (port 9876, auto-generated token, serves /)
beam daemon

# Restrict to a specific directory
beam daemon --root /data/shared

# Use a specific token and listen address
beam daemon --listen 0.0.0.0:9876 --token mysecrettoken

# Use your own TLS certificate
beam daemon --tls-cert /etc/beam/cert.pem --tls-key /etc/beam/key.pem
```

The daemon writes a discovery file to `~/.config/beam/daemon.toml` containing the token and port so that beam clients connecting over SSH can auto-discover the daemon.

### Connecting via beam://

```bash
# Using token in URL
beam beam://mytoken@nas:9876/data /local/data

# Using --beam-token flag
beam --beam-token mytoken beam://nas:9876/data /local/data

# Push to remote daemon
beam -a /local/data beam://mytoken@nas:9876/backup/data
```

The URL format is: `beam://[token@]host[:port]/path`

- **token** — bearer authentication token (required, via URL or `--beam-token`)
- **host** — hostname or IP address
- **port** — defaults to `9876` if omitted
- **path** — absolute path on the remote filesystem (relative to daemon's `--root`)

### Auto-Discovery

When the daemon starts, it writes its token and port to `~/.config/beam/daemon.toml`. This enables future SSH-based auto-detection where beam can automatically discover and connect to a running daemon on the remote host.

## Delta Transfer

Delta transfer is enabled by default for all remote connections (`--delta`, on by default). It uses rsync-style block matching to transfer only changed portions of files:

1. The receiver computes rolling xxHash checksums over fixed blocks of the existing destination file
2. The sender matches blocks against the source, transmitting only changed regions
3. Block verification uses BLAKE3 (not MD4 like rsync)
4. Block size is dynamic: `sqrt(filesize)` clamped to [512B, 128KB]

Disable with `--no-delta` if you know all files are new (avoids the checksum computation overhead).

```bash
# Sync with delta (default for remote)
beam -a /data user@nas:/backup/data

# Force full transfer, skip delta computation
beam -a --no-delta /data user@nas:/backup/data
```

### Beam Protocol Delta

The beam protocol supports server-side delta operations via three RPCs:

- **ComputeSignature** — daemon computes block signatures for an existing file
- **MatchBlocks** — daemon matches signatures against a source file
- **ApplyDelta** — daemon applies delta operations to reconstruct the file

This means block matching runs on the server with direct disk access, avoiding the overhead of transferring full block signatures over the network.

### Batch Small-File RPC

When transferring many small files (< 64 KB each) to a beam daemon, beam automatically batches them into single RPC calls (`WriteFileBatchReq`). Up to 100 files or 4 MB of data are bundled per batch. The server processes each file atomically (temp file + rename) and returns per-file results. This reduces per-file round-trips from 5 to 1/N.

### Destination Index

Before scanning, beam pre-walks the destination directory via a streaming `Walk` RPC and builds a local map of existing files. Skip detection (mtime + size match) uses O(1) map lookups instead of per-file `Stat` RPCs, eliminating the dominant source of latency for incremental transfers of many files.
